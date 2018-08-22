If running for the entire population, run on server (ifalik, pikelot, etc.)
First, check you have the correct java version on the server.
Download (if needed) from http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html, copy to server and unzip. Then you should have:

`../jdk1.8.0_181/bin/java -version`  
`java version "1.8.0_181"`  
`Java(TM) SE Runtime Environment (build 1.8.0_181-b13)`  
`Java HotSpot(TM) 64-Bit Server VM (build 25.181-b13, mixed mode)`  

## Raw input data
The raw scenario input data is located at

   `/nas/ivtmatsim/scenario/raw_input`

Eventually, there we should have microcensus etc., but right now it is the initial population from Kirill. These files are also generated, the "bare" raw data sources can be found on subversion: 

https://repos2.ivt.ethz.ch/svn/ivt_studies/trunk/baseline2010/

There you can also find the generated populations by Kirill Müller. The directory on NAS also contains additional files, like distributions and quantiles for the location assignment procedure. Eventually, this should also all be streamlined so that they only use the microcensus as an input.

## Making the config
Copy the baseline_scenario-0.0.1-SNAPSHOT-release.zip to the server and unzip.

Start by running MakeSwitzerlandScenarioConfig and give as an argument the name of the json file where you want to output (ex. switzerland_make_config.json). Type something like (replacing java by path_to_downloaded_java_folder/bin/java):

`java -cp baseline_scenario-0.0.1-SNAPSHOT/baseline_scenario-0.0.1-SNAPSHOT.jar:baseline_scenario-0.0.1-SNAPSHOT/libs/* ch.ethz.matsim.baseline_scenario.MakeSwitzerlandScenarioConfig switzerland_make_config.json`

and you should get a default file like this:

{  
  "inputPath" : null,  
  "outputPath" : null,  
  "inputDownsampling" : 1.0,  
  "outputScenarioScale" : 1.0,  
  "numberOfThreads" : 0,  
  "prefix" : "switzerland_",  
  "performIterativeLocationChoice" : false,  
  
  "includeFreight" : false,  
  "freightConfig" : {  
    "randomSeed" : 0,  
    "cumulativeDepartureProbabilityPath" : null,  
    "zoneCoordinatesPath" : null,  
    "zoneRadius" : 1000,  
    "freightVehiclesPaths" : {  
      "freightType1" : "path1",  
      "freightType2" : "path2"  
    }  
  }  
}  
 

## Making the scenario
To actually make a scenario, you will need to modify the json file you just created.
If you want to e.g. generate a 10% scenario, replace the default values in the first section to something like this:

"inputPath" : "/nas/ivtmatsim/scenario/raw_input",  
"outputPath" : "switzerland_10pct",  
"inputDownsampling" : 0.1,  
"outputScenarioScale" : 0.1,  
"numberOfThreads" : 0,  
"prefix" : "switzerland_",  
"performIterativeLocationChoice" : false  

### Freight
You may also choose to include freight in your scenario. To do so, change the includeFreight flag to true and replace the other default values to something like this:

"includeFreight" : true,  
"freightConfig" : {  
  "randomSeed" : 0,  
  "cumulativeDepartureProbabilityPath" : "freight/cumulative_probability_freight_departure_time.csv",  
  "zoneCoordinatesPath" : "freight/switzerland_zone_coordinates.csv",  
  "zoneRadius" : 1000,  
  "freightVehiclesPaths" : {  
    "UtilityVehicle" : "freight/utility_vehicles.csv",  
    "Truck" : "freight/trucks.csv",  
    "TractorTrailer" : "freight/tractor_trailers.csv"  
  }  
}   

### Running MakeSwitzerlandScenario
Now run MakeSwitzerlandScenario and give as an argument the json file you just modified:

`java -cp baseline_scenario-0.0.1-SNAPSHOT/baseline_scenario-0.0.1-SNAPSHOT.jar:baseline_scenario-0.0.1-SNAPSHOT/libs/* ch.ethz.matsim.baseline_scenario.MakeSwitzerlandScenario switzerland_make_config.json`

## Running your scenario
To run your scenario, you will need to provide the path to the config file of your recently created Switzerland scenario. You likely will want to specify the output folder for your simulations.
Therefore, type something like:

`java -Xmx50g -cp baseline_scenario-0.0.1-SNAPSHOT/baseline_scenario-0.0.1-SNAPSHOT.jar:baseline_scenario-0.0.1-SNAPSHOT/libs/* ch.ethz.matsim.baseline_scenario.RunSwitzerlandScenario scenario_folder/switzerland_config.xml --config:controler.outputDirectory simulation_output_folder`


