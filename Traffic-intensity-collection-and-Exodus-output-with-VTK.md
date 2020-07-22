# Goal of the VTK statistics
The VTK statistics aims to collect the traffic intensity of the components and sub components during the simulation. The collected traffic data are then outputed in a exodus file using VTK Exodus writer. This file can be read with Paraview.

# Architecture
The VTK statistic is developed as a part of the statistics module of sst-core.
It is composed of three mains classes :
* StatVTK : Collect the traffic intensity during the simulation.
* StatisticOutputEXODUS : Output the traffic intensity collected in an exodus file. The topology is provided by the parameters and transformed into some graphical drawable objects. This is done using the VTK library.
* vtkTrafficSource : Attach the temporal traffic intensity data to the VTK drawable objects.

## StatVTK
The StatVTK inherits from the MultiStatistic templated class and is defined in the vtk_stats.h header file:
```
class StatVTK : public MultiStatistic<uint64_t, int, double>
```
A MultiStatistic is a Statistic which takes a tuple as templated parameters:
```
template <class... Args>
using MultiStatistic = Statistic<std::tuple<Args...>>;
```
As a result, `MultiStatistic<uint64_t, int, double>` is the same as a `Statistic<std::tuple<uint64_t, int, double>>`

The statistic class has two member variables:
```
  // vtk_stat.h
  ...
  std::multimap<uint64_t, traffic_event> traffic_event_map_;
  Stat3DViz stat_3d_viz_;
```

The **traffic_event_map_** holds for every **time** of the simulation, the corresponding **traffic_event**
The **stat_3d_viz_** holds the geometry of the Statistic provided by the **Params** parameter of the **StatVTK constructor**.

The **StatVTK** needs three parameters for the collection : 
* The time of the event collected (uint64_t)
* The port number of the component (int)
* The value of the intensity collected (double)

The collection is done through the method : 
```
void addData_impl(uint64_t time, int port, double intensity);
```
A traffic_event is created using the time, the port and intensity parameters. Its structure is very simple :
```
struct traffic_event {
    uint64_t time_; // progress time
    int port_;
    //this is mutable due to the nonsense that is
    //C++ sets that does not allow modifying items in the set
    //even after collision
    mutable double color_;
    std::string compName_;

    traffic_event(uint64_t t, int port, double color, std::string compName) :
    time_(t), port_(port), color_(color), compName_(compName)
    {
    }

};
```
A **traffic_event** needs the name of the component on which it has been collected.
Once the traffic_event is created, it is inserted into a traffic_event_map.


## StatisticOutputEXODUS
The **StatisticOutputEXODUS** aims to output the traffic intensity collected into an Exodus file.
The class inherits from the **StatisticOutput** templated class : 
```
class StatisticOutputEXODUS : public StatisticOutput

public:
...
void output(StatisticBase* statistic, bool endOfSimFlag) override;
void endOfSimulation() override;
...

private:
 std::string              m_FilePath;
 std::multimap<uint64_t, traffic_event> m_traffic_progress_map;
 std::set<Stat3DViz, compare_stat3dviz> m_stat_3d_viz_list_;
```

The **output** method work as an aggregator of all the **StatVTK traffic_event_map_** member variable into the m_traffic_progress_map member variable of this class. In addition, all of the **StatVTK stat_3d_viz_** are aggregated into the m_stat_3d_viz_list_ member variable of this class: 
```
 if(endOfSimFlag) {
      StatVTK* vtkStat = dynamic_cast<StatVTK *>(statistic);
      for (const auto & eventIte : vtkStat->getEvents()) {
        m_traffic_progress_map.insert(eventIte);
      }

      m_stat_3d_viz_list_.insert(vtkStat->geStat3DViz());
    }
```
For the **StatVTK** statistic, that doesn't make sense to partially output the traffic intensity collected like it is done for other Statistics and all **StatisticFieldsOutput** output formats. That's why, the Exodus file is filled completely, at the end of the simulation : 

```
void StatisticOutputEXODUS::endOfSimulation()
{
    StatVTK::outputExodus(m_FilePath, std::move(m_traffic_progress_map),
                          std::move(m_stat_3d_viz_list_)
                          );

    // Close the file
    closeFile();
}
```

# How the exodus file is filled (using VTK)
TODO

# How to enable the statistic in a python parameters file
TODO 
The way that the VTK statistic can be enable is the same as for others [statistics](http://sst-simulator.org/SSTPages/SSTDeveloperSSTStatisticsAPI/)

For instance, the end of the python parameters file should contains : 
```
sst.enableStatisticForComponentType("macro.snappr_switch",'traffic_intensity',{"type":"sst.StatVTK"})
sst.setStatisticOutput("sst.statisticoutputexodus")
```

In this example, the _sst.StatVTK_ will be activated for the _macro.snappr_switch_ component and uses the _traffic_intensity_ registered by the some compatible components to do the collection. The _sst.statisticoutputexodus_ activates the _exodus_ output.

More details about how _traffic_intensity_ is registered are available [here](https://github.com/mperrinel/sst-macro/wiki/How-to-make-a-component-compatible-with-StatVTK).

