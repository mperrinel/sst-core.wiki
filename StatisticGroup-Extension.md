This page explains the modification done one the StatistGroup Object. It also assume that the new Statistic Python Object exists.

[Statistic Python Object](https://github.com/mperrinel/sst-core/wiki/Statistic-Python-Object) 

# What is new for the StatisticGroup in the python parameter file

This is how the old StatisticGroup API permits to add a Statistic to a group:

```
a = sst.Component("a", "ctest.CtestComponent")

group = sst.StatisticGroup("StatVTKGroup")
group.setOutput(sst.StatisticOutput("sst.statisticoutputexodus", {"filepath": "$HOME/trafEXODUS.e", "count_x":"4", "count_y":"4"}))

group.addComponent(a)
group.addStatistic("traffic_intensity", {"resetOnRead": False}))// New way to add a Statistic to a group
```
This is how the new StatisticGroup API permits to add a Statistic to a group:

```
a = sst.Component("a", "ctest.CtestComponent")

statA = a.setStatistic("traffic_intensity")
statA.addParams({"type":"sst.StatVTK"})

group = sst.StatisticGroup("StatVTKGroup")
group.setOutput(sst.StatisticOutput("sst.statisticoutputexodus", {"filepath": "$HOME/trafEXODUS.e", "count_x":"4", "count_y":"4"}))

#group.addComponent(a) // Deprecated
group.addStatistic(statA) // New way to add a Statistic to a group
```

The new way shows three differences : 
1. The addStatistic method permits to add a Statistic to a group using the new Statistic python object (**StatA** python variable in the example)
2. The addStatistic method doesn't permit to add a Statistic using its name and parameters anymore.
3. The addComponent method, which still work, is deprecated since it is confusing with the addStatistic method. Adding a component to a StatisticGroup only made sense in the case where one ore more Statistic are attached to group. Since that we can access the Statistic on the python file, we can now simply and directly add the Statistic to the group.


