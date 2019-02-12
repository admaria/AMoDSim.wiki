AMODSim is built on top of Omnet++. Therefore, it is recommended you have some knowledge of Omnet++ and you are able to run some scenarios in Omnet++, before using AMODSim.


One may run the simulations using the Omnetpp graphical user interfaces, _Tkenv_ or _Qtenv_. To do so, right click on your _.ini_ file (usually under the `simulations` directory), then `Run As --> OMNeT++ Simulation`.  
The graphical user interfaces are not recommended for large networks or fleet of vehicles. In that case, it is highly suggested to run the simulations by the Omnetpp command line interface, i.e., _Cmdenv_. The Cmdenv allows one to run multiple simulations at once by the `opp_runall` utility. The `opp_runall` utility executes the simulations using multiple CPUs and multiple processes. Here is an example of multiple CPUs Cmdenv simulations:

```
opp_runall −j7 ./src/AMoDSim   #number of CPU cores
           −c AMoDNetwork      #the configuration to run
           −u Cmdenv           #the user interface
           −f amodsim.ini      #the .ini file
           −r1..719            #the runs
```

The above example runs 7 out of 719 simulations at once in 7 CPUs.  

Please refer to https://github.com/admaria/AMoDSim/wiki/Configuration to write your own _.ini_ configuration file.
