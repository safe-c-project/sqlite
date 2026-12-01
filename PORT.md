# SQLite under Safe C

Branch `safe-c` of this fork ports SQLite's sources (`src/*.c`, `src/*.h`, and
the parser generator) to Safe C. Phase 1: the generated amalgamation compiles
through Safe C's front end with zero errors, and SQLite's behavior does not
change.

## How the count is taken

```
./configure --with-tcl=$(xcrun --show-sdk-path)/System/Library/Frameworks/Tcl.framework
make sqlite3.c
SDKROOT=$(xcrun --show-sdk-path) \
  /path/to/llvm-safe-c/build.noindex/bin/clang -fsafe-c -fsyntax-only \
  -ferror-limit=0 -w sqlite3.c 2>&1 | grep -c ' error: '
```

No `-D` options: this checks the default configuration of the amalgamation.

## Behavior gate

After each step, with the system clang:

- `make sqlite3 testfixture`, then a subset of the test suite, run with
  `./testfixture test/X.test` for each of: select1 select4 select6 insert
  insert4 expr func func3 where where2 join join2 trigger1 trigger2 alter
  alter2 altertab pragma json101 json102 date date2 btree01 delete update
  upsert1 window1 window2 with1 fkey1 fkey2 analyze vtab1 attach collate1
  printf autoinc index rowid types like sort subquery view e_select
  tkt-3998683a16 corrupt, and (from the second session) alter2 alter3 alter4
  altercol altercons altercons2 alterdropcol alterdropcol2 alterlegacy
  altertab2 altertab3 altertrig view2 view3 alterfault altermalloc (about
  50,000 test cases, 15 seconds). Each test's
  error count must match the count before the change. On the base commit
  func.test has 9 errors and json101.test 2, with the Tcl 8.5 that macOS ships;
  they are the same before and after every step.
- The same subset with a testfixture built with `OPTS=-DSQLITE_SAFEC_LAYOUT`
  and `-DSQLITE_DEBUG` (see below), which is the layout Safe C compiles. Its
  error counts must match a debug build of the base commit; its test counts
  may differ in the out-of-memory tests, which count allocations.
- `make quicktest` at milestones. On the base commit (c4a7aa7) it reports 90
  errors out of 996,041 tests, in 11 test files in each of its two
  configurations (Tcl 8.5 again). With `OPTS=-DSQLITE_SAFEC_LAYOUT` (after the
  union step) it reports the same: 90 errors, in the same 22 runs.
  At fd062bd (the `va_arg` step) both the plain and the layout quicktest
  again report 90 errors out of 996,041 and 996,101 tests, in the same 22
  runs as the base commit.
  At b41757c (the last code change) the same again: plain 90 errors out of
  996,041, layout 90 out of 996,101, the same 22 runs.
  At 9d0c3b1 (P4 a struct under the layout) the layout quicktest reports 94
  errors: the same 22 runs plus memsubsys1-4.5 (largest single allocation
  under 9,000 bytes) and stmtvtab1-150 (no statement over 5,000 bytes) in
  both configurations. Both measure memory: an opcode is about 136 bytes
  under the layout instead of 24. Plain builds are unchanged.
  At ffbcdb5 (the last code change of the second session): plain 90 errors
  out of 996,041 in the same 22 runs as the base commit; layout 94 out of
  996,079, the same 22 runs plus the two memory checks above.

## The layout of unions

Safe C does not allow a union to hold a pointer. `sqliteInt.h` defines
`SQLITE_SAFEC_LAYOUT` for Safe C (any compiler can be given it, so the layout
is tested by the ordinary test suite), and with it the unions that hold
pointers become structs. Plain builds are unchanged.

- The parser's `YYMINORTYPE`: `tool/lemon.c` emits `typedef struct` when
  `YYMINORSTRUCT` is defined, which `sqliteInt.h` does under
  `SQLITE_SAFEC_LAYOUT`. Every parser stack entry is read as the type of the
  symbol it holds, so nothing reads a member that was not written.
  `yy_reduce()` declares `yylhsminor` before its switch under the same
  macro, because a jump to a case label may not skip a struct that holds
  pointers.
- With `SQLITE_PTR_UNION`, defined as `struct` under the layout and `union`
  otherwise: `sqlite3.trace`, `FuncDef.u`, `Table.u`, `UnpackedRecord.u`,
  `Expr.u`, `Expr.x`, `Expr.y`, `SrcItem.u1` to `u4`, `NameContext.uNC`,
  `Parse.u1`, `Walker.u`, `VdbeCursor.ub` and `uc`, `Mem.u` (its `r`, `i` and
  `nZero` still share bytes in an inner union, as they hold no pointers),
  `WhereLevel.u`, `WhereLoop.u`, `WhereTerm.u`.
- `VdbeOp.p4` (second session): its generic writes and frees go through
  `vdbeP4Set()`, `vdbeP4Get()` and `vdbeP4Clear()` in vdbeaux.c, which under the
  layout use the member that `p4type` names (plain builds: `p4.p` as
  before).  An Op grows from 24 to about 136 bytes, so the first `aOp`
  allocation is counted in opcodes (`VDBE_FIRST_NOP`, 42), not 1KB, which
  `sqlite3VdbeAddOpList()` relies on.
- Two places relied on members sharing bytes, found by running the tests on
  the layout with `SQLITE_DEBUG`: `dupedExprStructSize()` tested `x.pList` to
  mean "x is set" (now it tests the member that is live), and
  `sqlite3SrcListDup()` set one member of `u4` in uninitialized memory (it
  clears `u4` first under the layout).
- Not converted yet: `VdbeOp.p4`, whose members are written as `p4.p` and
  read as typed pointers.

## Where it stands

4,370 errors, from 8,477 on the base commit (4,819 at the start of the second
session). What is left, by kind:

| Errors | Kind | What fixes it |
|---|---|---|
| 1,847 | strings: a `char *` buffer passed where a string is wanted, string locals that are not `__null_terminated`, indexing a string | the string migration below |
| 1,059 | indexing or stepping a pointer to one element | `__counted_by` on the remaining arrays and parameters: the tokenizer's input (`sqlite3GetToken`, 54), JSON's `aBlob` (`aBlob` may be borrowed with `nBlobAlloc` 0), btree page data (`aData`, `aCellIdx`, cells), the varint readers, `aRegIdx`, `aHeap`, the `sqlite3_exec` callback's `argv` |
| 605 | casts between pointer types | one trusted conversion per subclass pair, as for `sqlite3_stmt` and `unixFile` (virtual table and cursor objects, `sqlite3_pcache`, `MemFile`, `sqlite3_blob`), and typed accessors for hash data |
| 308 | structs with pointers read or cleared as bytes (`memcpy`, `memset`, `void *`) | struct assignment, or clearing whole objects |
| 190 | `const` or bounds dropped by a cast or assignment | `const` on the locals and parameters that never write |
| 165 | other: 35 compiler builtins (`__atomic_*`, `__builtin_*`), 32 functions returning a pointer into a buffer as one element, 17 library functions used by address (`aSyscall[]` in os_unix.c), ... | case by case |
| 118 | `void *` results with no bounds (hash data, page data) | typed accessors |
| 44 | local unions: bitvec.c `u.apSub`, wherecode.c `u.ax`, pcache1.c, `lx` | the same layout as the others; bitvec.c sizes its union to a fixed object size, so it needs care |
| 34 | locals passed by address, globals any thread can change | `__single`; `_Thread_local` or `__unsafe` for globals set at startup |

The functions with the most errors: `sqlite3Pragma` (151), `sqlite3VdbeExec`
(108), `sqlite3GetToken` (57), the `aSyscall[]` table in os_unix.c (40),
`jsonLookupStep` (36), `balance_nonroot` (34), `sqlite3_str_vappendf` (31).

### The string migration

Under Safe C a `const char *` parameter is a string (`__null_terminated`),
but a `char *` is a pointer to one char, and a local `const char *` is a
buffer with bounds.  SQLite keeps nearly every name and SQL text in `char *`
fields and locals.  The plan, in order:

1. The functions that make strings (`sqlite3DbStrDup`, `sqlite3DbStrNDup`,
   `sqlite3MPrintf`, `sqlite3VMPrintf`, `sqlite3_mprintf`,
   `sqlite3NameFromToken`, `sqlite3DbSpanDup`) return
   `char *__null_terminated`, each with one trusted conversion after it writes
   the terminator.
2. String fields (`Db.zDbSName`, `Table.zName`, `Column.zCnName`,
   `Index.zName`, `SrcItem.zName`, ...) become `char *__null_terminated`,
   `_Nullable` where they may be null.  Tried with `Db.zDbSName` alone: 55
   fewer errors, and the rest move to the locals that receive it.
3. Locals that hold strings become `const char *__null_terminated`.
4. Functions that edit a string in place (`sqlite3Dequote`, the case folders)
   index a copy made with `__null_terminated_to_indexable()`.

Parameters that only read a string are already `_Noescape` where that was
the only problem (48 functions).

Tried in the second session: making the constructors of step 1 return
`char *__null_terminated` on their own raised the count (+37 with only
`sqlite3DbStrDup`, `sqlite3DbStrNDup` and `sqlite3DbSpanDup`), because every
caller stores the result in a plain `char *`.  Steps 1 to 3 have to land
together, file by file, and were not started.

## Open problems

- Phase 2 (ownership, the ClangIR pass) has not been looked at: it runs only
  once the front end reports no errors.
- Unmarked pointer fields are non-null under Safe C, and loading a null from
  one traps at run time.  Most of SQLite's pointer fields can be null and
  need `_Nullable`; the front end does not report this.

## Trusted sites (`__unsafe`, `_Trusted`)

35 functions or macros are `__unsafe` (one of them also `_Trusted`), each with a
one-line comment above it saying why: 24 in allocators (malloc.c, mem1.c, where.c,
`allocSpace()`), 4 conversions between public and internal names (vdbe.h,
os_unix.c), 2 for P4 (vdbeaux.c), 1 for index arrays (build.c), and 4 in sqliteInt.h (`SQLITE_TRANSIENT`, SQL function pointers
from the application, and the two `va_arg` macros, used 112 times).

| Site | Why |
|---|---|
| `sqlite3SafecTransient()` (sqliteInt.h) | `SQLITE_TRANSIENT` is the integer -1 made into a function pointer; it is compared against, never called |
| `sqlite3SafecFuncStep()` (sqliteInt.h) | the application's SQL functions are declared in sqlite3.h without the bounds of `argv`; SQLite calls each with `argc` values. Used where they enter: `sqlite3_create_function*()`, `sqlite3_create_function16()`, and a virtual table's `xFindFunction` (vtab.c) |
| malloc.c: `sqlite3Malloc`, `sqlite3MallocZero`, `sqlite3_malloc`, `sqlite3_malloc64`, `sqlite3_realloc`, `sqlite3_realloc64`, `sqlite3Realloc`, `sqlite3DbMallocZero`, `sqlite3DbMallocRaw`, `sqlite3DbMallocRawNN`, `sqlite3DbRealloc`, `sqlite3DbReallocOrFree`, `mallocWithAlarm`, `sqlite3MallocSize`, `sqlite3DbMallocSize` | the allocator: it hands out raw memory (the lookaside slots, the configured `xMalloc`) of the size asked for. The allocating ones are marked `alloc_size` (`SQLITE_ALLOC_SIZE`, defined in sqlite3.h, nothing except under Safe C), so every caller gets a pointer with the bounds it asked for and is checked against them |
| mem1.c: `sqlite3MemMalloc`, `sqlite3MemFree`, `sqlite3MemSize`, `sqlite3MemRealloc`, `sqlite3MemInit`, `sqlite3MemSetDefault` | the default allocator back end: wraps the system `malloc`, keeping each allocation's size in a header word before it |
| vdbeaux.c `allocSpace()` | carves memory for a prepared statement's cells and cursors out of the space left over after its opcodes; marked `alloc_size`, so its callers get pointers with the bounds asked for |
| vdbe.h `sqlite3VdbeFromStmt()`, `sqlite3VdbeToStmt()` | `sqlite3_stmt` is never defined; every one SQLite hands out is a `Vdbe`. They replace 46 casts in vdbeapi.c, vdbeblob.c, prepare.c and legacy.c |
| os_unix.c `unixFileOf()`, `unixFileBase()` | a `unixFile` begins with its `sqlite3_file`; every file this VFS is handed was set up by it. They replace 61 casts |
| `SQLITE_VA_ARG`, `SQLITE_VA_PTR` (sqliteInt.h), 112 uses in main.c, printf.c, date.c, vdbeaux.c, vtab.c, btree.c | each reads one variadic argument as the type a printf format or a documented `sqlite3_config()`, `sqlite3_db_config()`, `sqlite3_test_control()` or `sqlite3_vtab_config()` verb says the caller passed; nothing can check that. The `__unsafe` block holds only the `va_arg` |
| vdbeaux.c `vdbeP4Set()`, `vdbeP4Get()` (Safe C layout only) | a P4 pointer handed over as `void *` is the type its `p4type` names; they store it in, and read it from, that member of the P4 struct |
| build.c `indexLayoutColumns()` | lays out an index's per-column arrays in the zeroed space allocated after it, and gives each its bounds |
| where.c `sqlite3WhereMalloc()`, `sqlite3WhereRealloc()` | allocate from the list of blocks a WhereInfo frees when it ends; marked `alloc_size` |

## Other changes

- `src/safec.h`: a copy of Safe C's `safec.h` (`safe-c-std/safec.h`, Apache-2.0
  with LLVM exception, not public domain), included by `sqliteInt.h` and
  copied into the amalgamation. The annotations expand to nothing for any
  other compiler.

## Log

| Date | Errors | Change |
|---|---|---|
| 2026-12-01 | 8,477 | upstream c4a7aa7, no changes |
| 2026-12-01 | 8,412 | safec.h included; `SQLITE_TRANSIENT` made by one trusted function |
| 2026-12-01 | 7,562 | the parser's minor type is a struct under `SQLITE_SAFEC_LAYOUT` |
| 2026-12-01 | 6,596 | unions that hold pointers are structs under `SQLITE_SAFEC_LAYOUT` (all but `VdbeOp.p4`) |
| 2026-12-01 | 6,247 | parser: `yylhsminor` declared outside the switch under the layout |
| 2026-12-01 | 5,974 | `_Noescape` on the string parameters of 22 internal functions that only read them (`sqlite3StrICmp`, `sqlite3FindTable`, `sqlite3AtoF`, ...) |
| 2026-12-01 | 5,902 | SQL functions take `sqlite3_value **__counted_by(argc) argv`; `FuncDef.xSFunc` and `xInverse` carry it (`SqlFuncStep`) |
| 2026-12-01 | 5,680 | allocators marked `alloc_size` under Safe C; their bodies (malloc.c, mem1.c) trusted |
| 2026-12-01 | 5,575 | `sqlite3.aDb` counted by `nDb`; attach, detach, open and `sqlite3CollapseDatabaseArray()` set the two together (`_Set`); three `aDb[sqlite3SchemaToIndex(...)]` reads split in two statements |
| 2026-12-01 | 5,499 | `Vdbe.aMem` and `Vdbe.apCsr` counted by `nMem` and `nCursor`; `sqlite3VdbeMakeReady()` builds them in locals and sets each with its count |
| 2026-12-01 | 5,360 | `_Noescape` on 19 more functions that only read their string parameters (`sqlite3AuthCheck`, `sqlite3CheckObjectName`, `sqlite3ErrorWithMsg`, ...) |
| 2026-12-01 | 5,266 | `sqlite3.h` gains `SQLITE_NOESCAPE` (`_Noescape` under Safe C, nothing otherwise) on `sqlite3_stricmp`, `sqlite3_strnicmp`, `sqlite3_strglob`, `sqlite3_strlike`, `sqlite3_result_error`, `sqlite3_str_appendall`, `sqlite3_exec`, and on their entries in `sqlite3ext.h` |
| 2026-12-01 | 5,162 | casts between `sqlite3_stmt` and `Vdbe` go through two trusted functions |
| 2026-12-01 | 5,111 | casts between `sqlite3_file` and `unixFile` go through two trusted functions |
| 2026-12-01 | 4,975 | every `va_arg` read is one trusted macro use (`SQLITE_VA_ARG`, `SQLITE_VA_PTR`) |
| 2026-12-01 | 4,878 | 92 locals whose address is passed to a function that stores one object through it (`&pPage`, `&zErr`, ...) declared `__single` |
| 2026-12-01 | 4,833 | the public allocators (`sqlite3_malloc`, `sqlite3_malloc64`, `sqlite3_realloc`, `sqlite3_realloc64`) carry `alloc_size` too |
| 2026-12-01 | 4,819 | 16 read-only static tables declared `const` (type names, mode tables, `aOp` maps), so no thread can change them |
| 2026-12-01 | 4,819 | a view whose column names are being computed is marked with `TF_ColsBusy`, not `nCol = -1` (build.c `viewGetColumnNames()`, select.c `selectExpander()`); no count change, it unblocks counting `aCol` |
| 2026-12-01 | 4,709 | `Table.aCol` counted by `nCol`; `sqlite3ColumnsFromExprList()` takes the `Table` and sets both; `sqlite3AddColumn`, ALTER ADD COLUMN, views and `sqlite3_declare_vtab` set them together |
| 2026-12-01 | 4,620 | `VdbeOp.p4` is a struct under the layout; its generic writes and frees go by `p4type` |
| 2026-12-01 | 4,492 | `Index.aiColumn` counted by `nColumn`, `azColl` and `aSortOrder` counted by it or null; one trusted `indexLayoutColumns()` lays the arrays out for `sqlite3AllocateIndexObject()` and `resizeIndexObject()`; `sqlite3IndexSetNColumn()` changes the count with them |
| 2026-12-01 | 4,401 | `WhereClause.a` counted by `nSlot`, `WhereLoop.aLTerm` by `nLSlot`; `sqlite3WhereMalloc()` and `sqlite3WhereRealloc()` carry `alloc_size` (trusted, like the other allocators) |
| 2026-12-01 | 4,370 | `Vdbe.aOp` counted by `nOpAlloc` (only used while code is generated, so `OP_Program` and `sqlite3VdbeFrameRestore()` set it to the running array's length), `VdbeFrame.aOp` by `nOp`, `Vdbe.aVar` by `nVar` |
