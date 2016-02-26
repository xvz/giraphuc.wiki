Welcome to the giraphuc (and graph-sr) wiki!

This wiki is currently under construction. In the mean time, please see the [graph-processing wiki](https://github.com/xvz/graph-processing/wiki/) for information on how to setup/use EC2 and on the structure of this repo.

This repo provides the implementation of GiraphUC (and Giraph async), as described in our [VLDB 2015 paper](http://www.vldb.org/pvldb/vol8/p950-han.pdf). It also provides the implementations of the synchronization techniques described in our upcoming [EDBT 2016 paper](http://edbticdt2016.labri.fr/?EDBT16_accepted_papers), which provides serializability for graph processing systems.

All implemented functionality are modular and can be turned on via flags. See the [benchmarking scripts](../tree/master/benchmark/giraph) for how to enable GiraphUC or Giraph async. In particular, the `*-serial.sh` scripts demonstrate enabling GiraphUC or Giraph async in conjunction with the different synchronization techniques.