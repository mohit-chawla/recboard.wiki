This page contains all the design choices (possibly contentious) along with reasons for them.


**Not using gRPC, why ?** 

_**Background (Concurrency in Oh dear Python!):**_

In Python, multithreading is ineffective at concurrency for CPU bound tasks due to the GIL (global interpreter lock). Extension modules can release the GIL in CPU bound tasks, but that isn't an option in pure Python. So we use libraries such as `multiprocessing`, `subprocess`, `concurrent.futures.ProcessPoolExecutor`, etc, to work around the GIL. These modules call `fork()` underneath the hood.

_**Our use-case and decision:**_ 

We initially planned to use gRPC based server for training models but could not go through with that idea because gRPC, as of today (09/26/2018), does not allow server side `fork()`. (Read more: [#15334](https://github.com/grpc/grpc/issues/15334), [#14892](https://github.com/grpc/grpc/issues/14892), [#13873](https://github.com/grpc/grpc/issues/13873) , [#8798](https://github.com/grpc/grpc/issues/8798), [#13412](https://github.com/grpc/grpc/issues/13412)). We need a process/thread separate from main server for training the requested model so that the server API is "async" and can return result to caller rather than timing out. 

Yes, we also considered
- _**streaming API:**_ more of a hack, but it was an unnecessary evil with client side memory usage implications, a memory that can be put to better use)
- _**preforking:**_ pre-forking like `unicorn` in ruby, but managing a pool would bring new set of challenges and we are short on time.

I wish this was all in golang, but we have a few compelling reasons to stay in python.

So, we decided to the keep the training service integrated in the main application for now. (Later, we can create a REST/gRPC based trainer which can reside in a GPU intensive system and can be used for training.)

