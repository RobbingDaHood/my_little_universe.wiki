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



# 2022/04/03

```
robbingdahood@robbingdahood-GL753VE:~$ printf "Time GetTimeStackState false" | ncat -C localhost 1337 | jq .
{
  "Time": {
    "StackState": {
      "event_stack": [],
      "last_processed_event_index": 0,
      "last_turn_timestamp": 1648974646793,
      "pause_at_turn": 200,
      "paused": false,
      "ready_for_next_turn": true,
      "turn": 6,
      "turn_min_duration_in_milli_secs": 0
    }
  }
}
robbingdahood@robbingdahood-GL753VE:~$ printf "Time GetTimeStackState false" | ncat -C localhost 1337 | jq .
{
  "Time": {
    "StackState": {
      "event_stack": [],
      "last_processed_event_index": 0,
      "last_turn_timestamp": 1648974650478,
      "pause_at_turn": 200,
      "paused": false,
      "ready_for_next_turn": true,
      "turn": 15,
      "turn_min_duration_in_milli_secs": 0
    }
  }
}
```

1 million constructs each with two production modules. 
```
        let mut construct = Construct::new(format!("{}{}", i, "The_base".to_string()), 500);
        let ore_production = ProductionModule::new(
            "PowerToOre".to_string(),
            vec![Amount::new(Product::PowerCells, 1)],
            vec![Amount::new(Product::Ores, 2)],
            1,
            0,
        );
        assert_eq!(Ok(()), construct.install(ProductionModuleType(ore_production.clone())));

        construct.push_event(&ConstructEventType::External(ExternalConstructEventType::RequestLoad(Amount::new(Product::PowerCells, 200))));
``` 

(1648974650478-1648974646793)/(15-6) = 409 ms 

Uses memory started at 900 MB ram, but 200 turns increased it to 4.8 GB ram. 

Used one CPU 100%, this is not multithreaded in handling turns, but could easily be added. 

## Saving 

In turn 0 then saving is nearly instant. Uses 403.78 MB, json. 

In turn 200 then it takes a long time. 

## Disabling the stacks

1. Memory: 870 MB
1. 200 turns: (1648977070766-1648977065772)/(25-11)=356.71
1. No increase in memory pr. turn. 
1. No increase in save time. 

I have to disable this for now; Then I can get back to it later: Like some kind of stream to file likely in bulks. 

## Evaluation 

Another favorite game of mine has 160 sectors. If I say there is 10 stations and 100 ships at average in each, then that gives 160*(10+100)=17600 constructs. So even with the lower 1.000.000 constructs then I am in a very good state. 