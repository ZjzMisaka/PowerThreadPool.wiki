```plantuml
@startuml

skinparam packageStyle rectangle
skinparam componentStyle uml2
skinparam linetype ortho

package "Public API" as PA{
  [PowerPool] as Pool
  [Group] as Grp
  [PowerPoolOption] as POpt
}

package "Execution Engine" as EE{
  [Worker] as Wkr
  [Status PingPong Checker] as SPC
  [WorkerContext] as Ctx
  [Stealable Priority Queue] as SPQ
}

package "Work Model" as WM {
  [WorkBase / Work<T>] as Work
  [WorkID] as WID
  [ExecuteResult] as Res
  [WorkOption] as WOpt
  [PowerPoolSynchronizationContext] as SyncCtx
}


package "Concurrency Primitives" as CP {
  [InterlockedFlag] as Flag
  [Spinner] as Spin
  [WorkGuard] as Guard
}


Pool ---> Wkr : dispatch work
Pool --> Grp : group management
Pool --> POpt : reads
Pool -[hidden]-> Work : creates

Wkr ---> SPQ : manage\n(get / set / steal)\nwork model
Wkr ---> SPC : heuristic debounce
Wkr -right--> Work : execute
Wkr ---> Ctx : bind thread

Work ---> WID
Work ---> Res : produce
Work ---> SyncCtx : async continuation
Work ---> WOpt : reads

@enduml
```