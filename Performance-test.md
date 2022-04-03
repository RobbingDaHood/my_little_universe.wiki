Unoptimized 9999999 constructs, run 9999 turns 

Snippet
```
{
  "Time": {
    "StackState": {
      "event_stack": [],
      "last_processed_event_index": 0,
      "last_turn_timestamp": 1647441068725,
      "pause_at_turn": 9999,
      "paused": false,
      "ready_for_next_turn": true,
      "turn": 17,
      "turn_min_duration_in_milli_secs": 0
    }
  }
}

λ printf "Time GetTimeStackState false" | ncat -C localhost 1337 | ./jq-win64.exe .
{
  "Time": {
    "StackState": {
      "event_stack": [],
      "last_processed_event_index": 0,
      "last_turn_timestamp": 1647441170075,
      "pause_at_turn": 9999,
      "paused": false,
      "ready_for_next_turn": true,
      "turn": 23,
      "turn_min_duration_in_milli_secs": 0
    }
  }
}
```


101350 milliseconds

so 16 seconds pr. turn. 

Same with --release flag

`cargo build --release`

`cargo run --release  performance_universe performance`

```
.
{
  "Time": {
    "StackState": {
      "event_stack": [],
      "last_processed_event_index": 0,
      "last_turn_timestamp": 1647441774566,
      "pause_at_turn": 9999,
      "paused": false,
      "ready_for_next_turn": true,
      "turn": 9,
      "turn_min_duration_in_milli_secs": 0
    }
  }
}

λ printf "Time GetTimeStackState false" | ncat -C localhost 1337 | ./jq-win64.exe .
{
  "Time": {
    "StackState": {
      "event_stack": [],
      "last_processed_event_index": 0,
      "last_turn_timestamp": 1647441784459,
      "pause_at_turn": 9999,
      "paused": false,
      "ready_for_next_turn": true,
      "turn": 15,
      "turn_min_duration_in_milli_secs": 0
    }
  }
}
```

(1647441784459- 1647441774566)/6 = 1648.83333333 
around 1.5 seconds. 


Main reason is lack of memory on this machine: It only have 8 and is running windows. i5-6500 cpu. 

SAve game took 1.14 GB for 1/3 of the files, but they are not that large because there are not that many events; That is a huge savegame. likely need to be optimized too at some point. 

There are room for multiple improvements: 
1. Add some multithreading (does not help if it is a memory issue) ¨
1. Make every contruct know what turn it will have an action instead of every turn it calculates. 

