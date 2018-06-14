### The following signatures are made available by including `dsm/dsm.h`

# Initializers

---

~ ```void *dsm_init (dsm_cfg *cfg);```

---
**Returns**: Pointer to shared memory map. Memory map is zero initialized.

This **must** be called once per process. The initializer requires a pointer to the configuration struct ```dsm_cfg``` in ```dsm_arbiter.h```. 

```
typedef struct dsm_cfg {
    unsigned int nproc;         // Total number of expected processes.
    const char *sid;            // Session identifier.
    const char *d_addr;         // Daemon address.
    const char *d_port;         // Daemon port.
    size_t map_size;            // Desired memory map size (page multiple).
} dsm_cfg;
```

The initializer creates or opens the initialization semaphore (as ```/dev/shm/sem.dsm_start```), creates or opens the shared memory file (as ```/dev/shm/dsm_file```), and, if it is the creator of the shared map, forks the session arbiter process. It then connects to the arbiter as soon as the initialization semaphore is released. All processes then wait to receive their global identifier. This call only returns once all processes have checked in.

**NOTE**: The daemon is currently not yet available. The fields ```d_addr``` and ```d_port``` are used to connect to the session server.



---

~ ```void *dsm_init2 (const char *sid, unsigned int nproc, size_t map_size)```

---

**Returns**: Pointer to shared memory map. Memory map is zero initialized.

A variant of ``dsm_init``. This automatically chooses ```d_addr``` to be ```127.0.0.1``` and ```d_port``` to be ```4200```.

# Destructors

---

~ ```void dsm_exit (void)```

---
**Returns**: Nothing.

The de-initializer function **must** be called once per process if the system is to successfully exit. It sends a disconnect message to the session arbiter, unmaps the shared memory file, and resets signal handlers previously used in synchronization.

# Directives & Semaphores

---

~ ```void dsm_barrier (void)```

---
**Returns**: Nothing.

The barrier directive blocks the calling process until all scheduled processes have synchronized at that point in the code. It dispatches a message to the session arbiter, which then sets the process as blocked and informs the session server. The session server sends a release message as soon as all scheduled processes have checked in.

---

~ ```void dsm_post_sem (const char *sem_name);```

---
**Returns**: Nothing.

The post call sends an "up" to the named semaphore identified with ```sem_name```. Semaphores with names longer than ```DSM_MSG_STR_SIZE``` are truncated. You are allotted 31 bytes (32, but the last is the null character) for your identifier name. If the semaphore does not exist, it is created. "Up" calls return immediately and do not block the caller.

---

~ ```void dsm_wait_sem (const char *sem_name);```

---
**Returns**: Nothing.

The wait call sends a "down" to the named semaphore identified with ```sem_name```. This call blocks until the server sends an acknowledgment back to the calling process. If the named semaphore does not exist, it is created. **A newly created semaphore has a value of 1**.











