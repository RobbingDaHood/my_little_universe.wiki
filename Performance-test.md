Unoptimized 99999999 constructs, run 9999 turns 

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
super@DESKTOP-CDA2BL0 ~/Desktop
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