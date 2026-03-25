```plantuml
@startuml
skinparam BackgroundColor #F5F7FA
!theme plain

skinparam defaultTextAlignment center
skinparam linetype ortho
skinparam nodesep 30
skinparam ranksep 40

skinparam ArrowColor #666666
skinparam ArrowThickness 1.5

skinparam rectangle {
    BackgroundColor #FFFFFF
    BorderColor #37474F
    RoundCorner 10
    Shadowing false
    FontColor #263238
    FontSize 13
}

skinparam package {
    BackgroundColor #EBF5FB
    BorderColor #90A4AE
    FontColor #263238
    FontSize 14
    Style rectangle
    RoundCorner 12
}

skinparam note {
    BorderColor #9E9E9E
    BackgroundColor #FFFDE7
    FontColor #424242
    FontSize 12
    RoundCorner 10
}

skinparam shadowing false

package "API & Client Layer" as L1 #E3F2FD {
    rectangle "**Client Application**" as Client #FFFFFF
}

package "Core Orchestration Layer" as L2 #E3F2FD {
    rectangle "**PowerPool**\n(Main API)" as Pool #FFFFFF
    rectangle "**PowerPoolOption**\n(Global Config)" as PoolOpt #FFFFFF
    rectangle "**Group**\n(Batch Control)" as Group #FFFFFF
    rectangle "**Dependency Controller**\n(Work Relations)" as DepCtrl #FFFFFF
}

package "Execution & Work Layer" as L3 #E3F2FD {
    rectangle "**Worker**\n(Execution Thread)" as Worker #FFFFFF
    rectangle "**Work / WorkBase**\n(Task Item)" as Work #FFFFFF
    rectangle "**WorkOption**\n(Task Config)" as WorkOpt #FFFFFF
    rectangle "**Custom SyncContext**\n(Async Support)" as SyncCtx #FFFFFF
}

package "Infrastructure & Collections Layer" as L4 #E3F2FD {
    rectangle "**Stealable Queues**\n(FIFO / LIFO / Deque / Custom)" as Queues #FFFFFF
    rectangle "**IStealablePriorityCollection**\n(Deque Ownership: Enforced / Not Enforced)" as ISPCollection #FFFFFF
    rectangle "**Lock-Free Helpers**\n(Atomic State Machine / WorkGuard)" as LockFree #FFFFFF
    rectangle "**Status PingPong Checker**\n(Heuristic Debounce)" as PingPong #FFFFFF
    rectangle "**Concurrent Collections**\n(Set / Observable)" as Collections #FFFFFF
}

Client -down-> Pool : Submits Work

Pool -right-> PoolOpt : Reads
Pool -down-> Worker : Orchestrates
Pool -down-> Work : Creates
Pool -down-> Group : Manages
Pool -down-> DepCtrl : Manages

Worker -right-> Queues : Polls / Steals
Worker -right-> PingPong : Checks State
Worker -down-> Work : Executes
Worker .down.> LockFree : Uses

Work -right-> WorkOpt : Reads
Work -right-> SyncCtx : Installs
Work .down.> LockFree : Uses

Group .down.> Collections : Uses
DepCtrl .down.> Collections : Uses

Queues -down-|> ISPCollection : Implements

L1 -[hidden]down-> L2
L2 -[hidden]down-> L3
L3 -[hidden]down-> L4

@enduml
```