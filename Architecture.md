```plantuml
@startuml
!theme plain
skinparam defaultTextAlignment center
skinparam linetype ortho
skinparam nodesep 20
skinparam ranksep 20
skinparam padding 1

skinparam rectangle {
    BackgroundColor #FFFFFF
    BorderColor #B0B0B0
    RoundCorner 0
}
skinparam package {
    BackgroundColor #F4F4F4
    BorderColor #DDDDDD
    FontColor #555555
}
skinparam arrowColor #888888

' --- Packages & Components ---

package "Client Code" {
    rectangle "Client Application" as ClientApp
}

package "Core Orchestration" {
    rectangle "**PowerPool**\n<size:12>(Core/PowerThreadPool*.cs)</size>\nMain orchestrator and public API" as PowerPool
    rectangle "**PowerPoolOption**\n<size:12>(Options/PowerPoolOption.cs)</size>\nPool-level configuration" as PowerPoolOption
}

package "Execution Layer" {
    rectangle "**Worker**\n<size:12>(Core/Worker.cs)</size>\nDedicated thread with local work queue" as Worker
    rectangle "**WaitingWorkQueue**\n<size:12>(Collections/IStealablePriorityCollection.cs)</size>\nPer-worker stealable priority queue\n(IStealablePriorityCollection<WorkItemBase>)" as WaitingWorkQueue
}

package "Work Management" {
    rectangle "**WorkBase**\n<size:12>(Works/WorkBase.cs)</size>\nAbstract scheduled work item" as WorkBase
    rectangle "**Work<T>**\n<size:12>(Works/Work*.cs)</size>\nTyped work item with result\n(func/action)" as WorkT
    rectangle "**WorkOption**\n**WorkOption<T>**\n<size:12>(Options/WorkOption*.cs)</size>\nWork-level configuration" as WorkOption
}

package "Coordination Systems" {
    rectangle "**WorkDependencyController**\n<size:12>(Helpers/Dependency/WorkDependencyController.cs)</size>\nManages work dependencies" as WorkDependencyController
    rectangle "**Group**\n<size:12>(Groups/Group.cs)</size>\nLogical grouping &\nbulk operations on works" as Group
}

package "Helpers" {
    rectangle "**StatusPingPongChecker**\n<size:12>(Helpers/StatusPingPongChecker.cs)</size>\nDetects worker idle/ping-pong patterns\nHeuristic idle/ping-pong detection" as StatusPingPongChecker
    rectangle "**PowerPoolSynchronizationContext**\n**PowerPoolSynchronizationContext<T>**\n<size:12>(Helpers/Asynchronous/PowerPoolSynchronizationContext*.cs)</size>\nCaptures async continuations\nonto the pool" as PowerPoolSyncContext
    rectangle "**InterlockedFlag<TEnum>**\n<size:12>(Helpers/LockFree/InterlockedFlag.cs)</size>\nLock-free enum state machine" as InterlockedFlag
    rectangle "**WorkGuard**\n<size:12>(Helpers/LockFree/WorkGuard.cs)</size>\nEnsures worker/Work consistency\nFreezes worker while\nstopping/canceling a work" as WorkGuard
}

package "Collections Infrastructure" {
    rectangle "**Priority Queues**\n<size:12>(Collections/ConcurrentStealablePriority*.cs)</size>\nQueue / Stack / Deque\nimplementations" as PriorityQueues
    rectangle "**ConcurrentSet<T>**\n<size:12>(Collections/ConcurrentSet.cs)</size>\nThread-safe set" as ConcurrentSet
    rectangle "**ConcurrentObservableCollection<T>**\n<size:12>(Collections/ConcurrentObservableCollection.cs)</size>\nObservable, thread-safe source\nfor Watch(...)" as ConcurrentObservableCollection
}

' --- Layout helpers (no semantic meaning) ---

WorkT -[hidden]down-> WorkOption
WorkDependencyController -[hidden]down-> Group
StatusPingPongChecker -[hidden]down-> PowerPoolSyncContext
PowerPoolSyncContext -[hidden]down-> InterlockedFlag
InterlockedFlag -[hidden]down-> WorkGuard
PriorityQueues -[hidden]down-> ConcurrentSet
ConcurrentSet -[hidden]down-> ConcurrentObservableCollection
PowerPoolSyncContext -[hidden]right-> ConcurrentSet

' --- Relationships ---

ClientApp --> PowerPool

PowerPool -left-> PowerPoolOption

PowerPool *-- Worker
PowerPool --> WorkBase
PowerPool --> WorkDependencyController
PowerPool -- Group

Worker o--> WaitingWorkQueue
Worker --> StatusPingPongChecker
WaitingWorkQueue <|.. PriorityQueues

WorkT --|> WorkBase
WorkBase ..> WorkOption
WorkT ..> WorkOption

PowerPool --> ConcurrentObservableCollection
ConcurrentObservableCollection --> Group
WorkDependencyController --> ConcurrentSet
Group --> ConcurrentSet

PowerPool ..> PowerPoolSyncContext

Worker ..> InterlockedFlag
WorkBase ..> InterlockedFlag
WorkT ..> InterlockedFlag
ConcurrentObservableCollection .left.> InterlockedFlag
PowerPool ..> InterlockedFlag

WorkT ..> WorkGuard

@enduml
```