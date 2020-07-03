This page explains the modification done one the StatistGroup Object. It also assume that the new Statistic Python Object exists.

[Statistic Python Object](https://github.com/mperrinel/sst-core/wiki/Statistic-Python-Object) 

# What is new for the StatisticGroup in the python parameter file

This is how the old StatisticGroup API permits to add a Statistic to a group:

```
a = sst.Component("a", "ctest.CtestComponent")

group = sst.StatisticGroup("StatVTKGroup")
group.setOutput(sst.StatisticOutput("sst.statisticoutputexodus", {"filepath": "$HOME/trafEXODUS.e", "count_x":"4", "count_y":"4"}))

group.addComponent(a)
group.addStatistic("traffic_intensity", {"resetOnRead": False}))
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
3. The addComponent method, which still work, is deprecated since it is confusing with the addStatistic method. Adding a component to a StatisticGroup only made sense in the case where one ore more Statistic are attached to group. Since that we can access the Statistic on the python file, we can now directly add the Statistic to the group.

# How does that work

The pymodel_statgroup file has been modified to be compatible with a StatisticPy_t object:

```
 // pymodel_statgroup.cc - sgAddStat method
 ...
 ConfigStatGroup *csg = ((StatGroupPy_t*)self)->ptr;

 if ( PyObject_TypeCheck(args, &PyModel_StatType)) {
        csg->addStatistic(((StatisticPy_t*)args)->obj->getID());
    } else {
        PyErr_SetString(PyExc_TypeError, "Expected Statistic type");
        return nullptr;
    }
 ...
```

This **sgAddStat** method share basically the same logical as the **sgAddComp** method.
The **args** coming from python are expected to be a Statistic object.

This code also shows that the **addStatistic** method of the **ConfigStatGroup** class expects now a StatisticId_t instead of the name and the parameters of the Statistic.

## Update of the ConfigStatGroup type
The main update of the ConfigStatGroup class is about its **statistics** member variable that has changed from : 
```
std::map<std::string, Params> statistics;
```
to : 
```
std::vector<StatisticId_t> statistics;
```

The new version holds only the id of a Statistic. This modification impacts the ConfigStatistiGroup class itself in the way that the **addStatistic** method requests now a StatisticId_t as a parameter and the **StatisticGroup** class for which its **statNames** member variable has changed from : 
```
std::vector<std::string> statNames;
```
to : 
```
std::vector<StatisticId_t> statNames;
```

## Update of the StatisticGroup

The StatisticGroup class, which is widely used by the **StatEngine** class has been updated:
1. The method containsStatistic, which wasn't used anywhere, has been removed
2. The method claimsStatistic, which was confusing, has been removed
3. The **statNames** member variable, has been renamed to **statistics** since it contains some **StatisticId_t** and not some Statistic names anymore.

## Update of the StatProcessingEngine

The St StatProcessingEngine tEngine class holds two members variables dedicated to the StatisticGroup:
1. The **m_defaultGroup**. If a Statistic is not associated with any specific StatisticGroup, the StatEngine will affected it to the default group.
2. The **m_statGroups** which is a vector of StatisticGroup. Every StatisticGroup created from the python file are listed here.


Specifically to the StatisticGroup, the **Setup** method of the StatEngine is responsible to : 
1. Fill the **m_statGroups** using the ConfigStatGroup list found from the ConfigGraph.
2. Update every StatisticGroup member variable using their statistics. 

The **Setup** method loops on the StatisticGroup and fill the **components** member variable with the components associated to the ConfigStatic found using the **statistics** member variable. That way, we can ensure that every **components** and **statistics** variable members of every StatisticGroup are corresponding. In addition, another loop permits to ensure that every components knows every statistics of the same group. That is done by finding the ConfigComponent using the graph and the StatisticId_t and calling the **addStatistic** and the **setStatisticParameters** method on it.

The **registerStatisticCore** method has been updated. The old **getGroupForStatistic** method has been removed and replaced by a simple loop on the **m_statGroups** member variable to find a group corresponding to the **StatisticBase** Component provided as a parameter. If no specific group is found, it uses the default group. Finally the **addStatistic** method of the group is used to add the stat parameter.

