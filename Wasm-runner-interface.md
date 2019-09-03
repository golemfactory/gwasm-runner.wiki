## Split

```rust
fn split(a : Args) -> Vec<(u64, u64)> {
  vec![(10,20), (0,0)]
}
```

Execution:

`(prg) split <work_dir> args...`

Output:
 - file: tasks.json
 - for each blob: <uuid>.bin

tasks.json:
`[ <task_def>, <task_def>, ... ]`

```json
[ 
   [ {"meta": 10 }, {"meta": 20 } ],
   [ {"meta": 0 }, {"meta": 0 } ]
]
```

task_def:
` [ { meta: ... }, { blob: ...path... } ]`

 * meta - serde serialized + deserailized type
 * blob - path to binary data
 * output - marker for output blob. (from exec signature).

## Exec

```rust
fn exec((a,b) : (u64, u64)) -> (u64, Blob) {
   ....
}
```


Execution:

`(prg) exec task.json task_out.json`

task.json: <task_def>

```json
[ 
  {"meta": 10 }, 
  {"meta": 20 },
  {"blob": "dac318c4-ce39-11e9-9817-c380b730377d.in" }
  {"output": "e3b28442-ce39-11e9-96da-b72273d4cd71.out" }
]
```

Output:
* file: task_out.json

`[ {"meta": 99 }, {"blob": "e3b28442-ce39-11e9-96da-b72273d4cd71.out"} ]`

# Merge

```rust
fn merge(a : Args, tasks : Vec<((u64, u64), (u64, Blob))>) -> () {
....
}
```

Execution:

`(prg) merge tasks.json tasks_output.json -- args....`


