This page specifies the interface between the `gwasm-runner` and wasm app.

A wasm app is compatible with `gwasm-runner` if it conforms to described below command-line API and json schemas for input and output metadata files.

Our API consists of just three methods:
* split
* execute
* merge

We assume that `split` and `merge` commands are executed on Requestor side, and `execute` can be executed at both sides:  Requestor (local mode) and Provider (Golem Unlimited and Brass Golem modes).

### Restrictions
* `gwasm-runner` does not provide means for direct communication between `execute` invocations.
* app is single step map-reduce app (just split-execute-merge, no subsequent iterations) 


## Split
Cut problem into subproblems

#### synopsis
`(app.wasm) split <work_dir> args...`


#### input 
* `work_dir` where output files will be saved
* command-line arguments

#### output:
 - file: `tasks.json`
 - file for each input blob: `<uuid>.in`
 - file for output `<uuid>.out`

##### tasks.json:
`[ <task_def>, <task_def>, ... ]`

##### task_def:
` [ { meta: ... }, { blob: ...path... }, { output: ...path... } ]`

 * meta - serde serialized + deserialized type
 * blob - path to binary data
 * output - a marker for output blob. (deduced from the `execute` signature).


#### example
```rust
fn split(a : Args) -> Vec<(u64, u64)> {
  vec![(10,20), (0,0)]
}
```

##### output
tasks.json
```json
[ 
   [ {"meta": 10 }, {"meta": 20 } ],
   [ {"meta": 0 }, {"meta": 0 } ]
]
```

## Execute
Actual subproblem processing

#### synopsis
`(app.wasm) exec task.json task_out.json`

##### input
* file `task.json`: single [`<task_def>`](#task_def) from `tasks.json` (a result of `split`)

##### output
file: task_out.json

#### example
```rust
fn execute((a, b) : (u64, u64)) -> (u64, Blob) {
   ....
}
```
##### input 
* file `task.json`
```json
[ 
  {"meta": 10 }, 
  {"meta": 20 },
  {"blob": "dac318c4-ce39-11e9-9817-c380b730377d.in" }
  {"output": "e3b28442-ce39-11e9-96da-b72273d4cd71.out" }
]
```
* file `dac318c4-ce39-11e9-9817-c380b730377d.in`

##### output
* file `task_out.json`

`[ {"meta": 99 }, {"blob": "e3b28442-ce39-11e9-96da-b72273d4cd71.out"} ]`

* file `e3b28442-ce39-11e9-96da-b72273d4cd71.out`

## Merge

Consolidate results from subproblems into final result

#### synopsis

`(app.wasm) merge tasks.json tasks_out.json -- args....`

##### input

* file [`tasks.json`](#tasksjson) - a result from `split`
* file `tasks_out.json` - outputs `task_out.json` from all executions put in json array
* all output files from all executons listed in `tasks_out.json` (the `<uuid>.out` files)
* command line arguments (same as in `split`)

##### output
Unrestricted. Arbitrarily defined by app creator. Probably output file or sth written to stdout.

#### example

```rust
fn merge(a : Args, tasks : Vec<((u64, u64), (u64, Blob))>) -> () {
....
}
```


