This page explain the architecture of the new Statistic Python Object

# How to create a Statistic Python Object

The current Statistic API of sst-core permits to enable a statistic for a component : 

```
a = sst.Component("a", "ctest.CtestComponent")
a.enableStatistics(["traffic_intensity"], {"type":"sst.StatVTK"})
```

The first line creates a component named **a** of type **ctest.CtestComponent**.
The second line enables a statistic named **traffic_intensity** of type **sst.StatVTK**.

This way to create a statistic doesn't permit to have an access on any statistic python object because the **enableStastics** method doesn't return anything.

This fork provides a new way to create a statistic that returns a statistic python object : 

```
a = sst.Component("a", "ctest.CtestComponent")
statA = a.setStatistic("traffic_intensity")
statA.addParams({"type":"sst.StatVTK"})
```

The second line creates a statistic named **traffic_intensity**.
The third line brings the type **sst.StatVTK** to the statistic object using **addParams** method.

# How does that works
The idea was to reproduce the mechanism of subComponent creation:
```
subA = a.setSubComponent("port0", "ctest.ActivePort")
```
This line shows the way to create a subComponent from a component. The way to create a statistic for a component is basically the same.
The difference are **setStatistic** method used only one parameter instead of two for **setSubComponent** and the type of the object returned is not the same.

## The new class pymodel_stat