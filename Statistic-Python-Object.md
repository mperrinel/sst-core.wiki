This page explains the architecture of the new Statistic Python Object and the modification done on the Current Statistic API.

# How to create a Statistic Python Object

The current Statistic API of sst-core permits to enable a statistic for a component : 

```
a = sst.Component("a", "ctest.CtestComponent")
a.enableStatistics(["traffic_intensity"], {"type":"sst.StatVTK"})
```

The first line creates a Component named **a** of type **ctest.CtestComponent**.
The second line enables a Statistic named **traffic_intensity** of type **sst.StatVTK**.

Creating a Statistic by this way doesn't permit to have an access on it because the **enableStastics** method doesn't return anything.

This fork provides a new way to create a Statistic which can be modified from the python parameter file : 

```
a = sst.Component("a", "ctest.CtestComponent")
statA = a.setStatistic("traffic_intensity")
statA.addParams({"type":"sst.StatVTK"})
```

The second line creates a Statistic named **traffic_intensity**.
The third line brings the type **sst.StatVTK** to the Statistic object using its **addParams** method.

# How does that work
The idea is to reproduce the mechanism of SubComponent creation:
```
subA = a.setSubComponent("port0", "ctest.ActivePort")
```
This line shows the way to create a SubComponent from a Component. Creating a Statistic for a Component is basically the same thing.
The differences between **setStatistic** and **setSubComponent** methods are that the first one uses only one parameter when the other one uses two parameters, and the type of the object returned is not the same.

## Update of the ConfigComponent class

The pymodel_comp.cc file holds the **componentMethods** table which defines the associations between the methods of a Component in python and its corresponding C++ methods:

```
// pymodel_comp.cc - static PyMethodDef componentMethods[]
...
{   "setStatistic",
        compSetStatistic, METH_VARARGS,
        "Bind a statistic with name <name>"},
{   "setSubComponent",
        compSetSubComponent, METH_VARARGS,
        "Bind a subcomponent to slot <name>, with type <type>"}
...
```

Calling **setSubComponent** method on a Component python object results in calling the **compSetSubComponent** C++ method. As a same way, the **setStatistic** python method is associated to the **compSetStatistic** C++ method.

The **compSetStatistic** is the new method that permits to : 
1.  Create a new **ConfigStatistic** object and providing it to the **enabledStatistics** vector, which is a member variable of the ConfigComponent object. This part is also done by the **enableStatistic** method of the current API .
2.  Create a Statistic python object and returns it to the python side.

## The new ConfigStatistic type
The ConfigGraph class holds a **SparseVectorMap<ComponentId_t,ConfigComponent>** as a member variable. Each time a Component is created from the python file, a corresponding **ConfigComponent** is created and added to the **SparseVectorMap** of the **ConfigGraph**. The ConfigComponent contains all of the Component parameters and can be manipulated from the python parameter file. Indeed, calling the **setSubComponent** method from the python file results on a creation of a ConfigComponent that is added to the **subComponents** vector of the ConfigComponent. In the same way, calling the method **setStatistic** results on creating and adding a ConfigStatistic to the **enabledStatistics** vector of the ConfigComponent.
The **enabledStatistics** vector is not a new member variable of the ConfigComponent structure, but its type has been changed from StatisticInfo (which becomes deprecated) to ConfigStatistic : 

```
// ConfigGraph.h - ConfigStatistic class
 StatisticId_t id;                /*!< Unique ID of this statistic */
 ComponentId_t compId;            /*!< Unique ID of this component */
 std::string name;
 Params params;
```
A ConfigStatistic holds the name and the parameters of a Statistic. In addition, it also have a StatisticId_t and a ComponentId_t. The StatisticId_t is a new feature that permits to a Statistic to be found from the Graph. This StatisticId_t is computed exactly as the same way as a ComponentId_t for a SubComponent. By this way, we can ensure that every statistics have a unique Id even if they are created from different components. The ComponentId_t member variable of a ConfigStatistic is the id of the ConfigComponent used to create it.

## The pymodel_stat

The **setStatistic** method of a ConfigComponent is responsible of the the Statistic python object creation, in case of the success of the  ConfigStatistic creation :

```
PyObject *statObj = PyObject_CallObject((PyObject*)&PyModel_StatType, argList);
```
PyModel_StatType refers to the PyTypeObject defined in the pymodel_stat.cc file : 

```
PyTypeObject PyModel_StatType = {
    PyVarObject_HEAD_INIT(nullptr, 0)
    "sst.Statistic",           /* tp_name */
    sizeof(StatisticPy_t),     /* tp_basicsize */
    0,                         /* tp_itemsize */
    (destructor)statDealloc,   /* tp_dealloc */
...
    statisticMethods,                /* tp_methods */
...
    (initproc)statInit,        /* tp_init */
...
   0,                         /* tp_version_tag */
};
```

The **statInit** method is called at the creation of the object and contructs the new **PyStatistic** object which is directly affected to the  **StatisticPy_t** object and the **statisticMethods** refers to a table of allowed methods accessible from the Python side and associated to some C++ methods : 

```
// pymodel_stat.cc

static int statInit(StatisticPy_t *self, PyObject *args, PyObject *UNUSED(kwds))
{
...
    PyStatistic *obj = new PyStatistic(self,id);
    
    self->obj = obj; // self is of type StatisticPy_t *;
...
}

static PyMethodDef statisticMethods[] = {
    {   "addParam",
        statAddParam, METH_VARARGS,
        "Adds a parameter(name, value)"},
    {   "addParams",
        statAddParams, METH_O,
        "Adds Multiple Parameters from a dict"},
     {   nullptr, nullptr, 0, nullptr }
};
```

The **PyStatistic** and the **StatisticPy_t** structures are defined in the pymode_stat.h file. These structures makes the link between the Statistic created in the python file and the ConfigStatistic class. Indeed, the **StatisticPy_t** has a **PyStatistic** pointer as a member variable which has a **getStat** method that permits to find the ConfigStatistic object using the graph.

