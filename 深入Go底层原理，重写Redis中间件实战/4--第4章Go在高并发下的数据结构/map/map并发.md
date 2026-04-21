![](.topwrite/assets/image_1723628445447.png)
![](.topwrite/assets/image_1723628469862.png)
![](.topwrite/assets/image_1723628538944.png)
![](.topwrite/assets/image_1723628608191.png)
```
type Map struct {
   mu Mutex

   // read contains the portion of the map's contents that are safe for
   // concurrent access (with or without mu held).
   //
   // The read field itself is always safe to load, but must only be stored with
   // mu held.
   //
   // Entries stored in read may be updated concurrently without mu, but updating
   // a previously-expunged entry requires that the entry be copied to the dirty
   // map and unexpunged with mu held.
   read atomic.Value // readOnly

   // dirty contains the portion of the map's contents that require mu to be
   // held. To ensure that the dirty map can be promoted to the read map quickly,
   // it also includes all of the non-expunged entries in the read map.
   //
   // Expunged entries are not stored in the dirty map. An expunged entry in the
   // clean map must be unexpunged and added to the dirty map before a new value
   // can be stored to it.
   //
   // If the dirty map is nil, the next write to the map will initialize it by
   // making a shallow copy of the clean map, omitting stale entries.
   dirty map[any]*entry

   // misses counts the number of loads since the read map was last updated that
   // needed to lock mu to determine whether the key was present.
   //
   // Once enough misses have occurred to cover the cost of copying the dirty
   // map, the dirty map will be promoted to the read map (in the unamended
   // state) and the next store to the map will make a new dirty copy.
   misses int
}

// readOnly is an immutable struct stored atomically in the Map.read field.
type readOnly struct {
   m       map[any]*entry
   amended bool // true if the dirty map contains some key not in m.
}
```
```
type entry struct {
   // p points to the interface{} value stored for the entry.
   //
   // If p == nil, the entry has been deleted, and either m.dirty == nil or
   // m.dirty[key] is e.
   //
   // If p == expunged, the entry has been deleted, m.dirty != nil, and the entry
   // is missing from m.dirty.
   //
   // Otherwise, the entry is valid and recorded in m.read.m[key] and, if m.dirty
   // != nil, in m.dirty[key].
   //
   // An entry can be deleted by atomic replacement with nil: when m.dirty is
   // next created, it will atomically replace nil with expunged and leave
   // m.dirty[key] unset.
   //
   // An entry's associated value can be updated by atomic replacement, provided
   // p != expunged. If p == expunged, an entry's associated value can be updated
   // only after first setting m.dirty[key] = e so that lookups using the dirty
   // map find the entry.
   p unsafe.Pointer // *interface{}
}
```

![](.topwrite/assets/image_1723628867215.png)
![](.topwrite/assets/image_1723629060443.png)
![](.topwrite/assets/image_1723629131235.png)
![](.topwrite/assets/image_1723629184905.png)
![](.topwrite/assets/image_1723629231857.png)


![](.topwrite/assets/image_1723629333544.png)
![](.topwrite/assets/image_1723629317694.png)
![](.topwrite/assets/image_1723629302944.png)

读写与追加分离，为了处理扩容引发的问题
![](.topwrite/assets/image_1723629500904.png)
写多读多，追加少，用sync.Map