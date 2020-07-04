Turns out someone wanted to know exactly what led to The Deadlock, so I thought of writing it down for future references.

The tale of The Legendary Deadlock:

We managed concurrency control in our code instead of using database, because why not. Particularly, there was a central map of user objects, with a RW-Lock for accessing it, and each user object itself had a RW-Lock.

Whenever a transaction involving a user is to be performed, the `getUser(id)` method was invoked. Here's what the method basically did:

```go
func getUser(id uint32) (user User, unlockChan <-chan struct{}) {
    usermap.Lock()
    defer usermap.Unlock()  // <-------- cause of problem

    user := userMap.m[id]
    user.Lock()

    unlockChan = make(chan struct{})
    defer func() {
        <-unlockChan
        user.Unlock()
    }()
}
```

When a OrderFill transaction was to be done between two users A and B, I was careful in calling `getUser(A)` before `getUser(B)` if A < B. However, this still caused The Deadlock. Here's what happened:

Two OrderFill transactions T1(A->B), T2(B->C) came in. The following interleaving lead to The Deadlock:

```
T1 map.Lock
T1 A.Lock
T1 map.Unlock

T2 map.Lock
T2 B.Lock
T2 map.Unlock

T1 map.Lock
T1 waits on B.Lock forever, because T2 will wait on map.Lock forever

T2 map.Lock

<nothing matters now>
```

Also to be noted: we tried restarting the server hoping that The Deadlock would go away, but on restarting the server, the code would read unfinished transactions and try to execute them, and The Deadlock would happen again.

The fix was simply to unlock the user map as soon as the user has been read from it, not wait for the user's lock to be acquired before releasing the map's lock.