Welcome to the giraphuc (and graph-sr) wiki!

This wiki is currently under construction. In the mean time, please see the [graph-processing wiki](https://github.com/xvz/graph-processing/wiki/) for information on how to setup/use EC2 and on the structure of this repo.

This repo provides the implementation of both:

1. GiraphUC (and Giraph async), as described in our [VLDB 2015 paper](http://www.vldb.org/pvldb/vol8/p950-han.pdf).

2. The synchronization techniques described in our [EDBT 2016 paper](http://openproceedings.org/2016/conf/edbt/paper-244.pdf), which provides serializability for graph processing systems.

Note that the "Giraph async" described in our EDBT paper corresponds to GiraphUC, which uses the BAP model. It is not the same as the Giraph async described in our VLDB paper, which uses the AP model and is less performant. The synchronization techniques work for both BAP and AP.

#### Compiling
To compile a working GiraphUC (with serializability), first clone the [official Giraph repository](https://git-wip-us.apache.org/repos/asf?p=giraph.git) into a folder `giraph-110/` and checkout/reset it to commit 065d718d79. Then copy or clone [this repo's `giraph-110/`](https://github.com/xvz/giraphuc/tree/master/giraph-110) over it.

Similarly for GraphLab: clone the [official repository](https://github.com/dato-code/PowerGraph) and checkout/reset to commit ab1aae5 or f415a26 and copy or clone over this repo's corresponding folders (`graphlab-ab1aae5/` or `graphlab-f415a26/`).

#### Scripts
All implemented functionality are modular and can be turned on via flags. See the [benchmarking scripts](../tree/master/benchmark/giraph) for how to enable GiraphUC or Giraph async. In particular, the `*-serial.sh` scripts demonstrate enabling GiraphUC or Giraph async in conjunction with the different synchronization techniques.