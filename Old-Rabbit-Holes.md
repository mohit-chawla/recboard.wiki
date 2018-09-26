**Not using gRPC, why ?** 
We initially planned to use gRPC based server for training models but could not go through with that idea because gRPC, as of today (09/26/2018), does not allow server side fork(). We needed fork so that the rpc can trigger training in a separate and process and can return to the caller.

So, we decided to the keep the training service integrated in the main application for now. (Later, we can create a REST/gRPC based trainer which can reside in a GPU intensive system and can be used for training.)
