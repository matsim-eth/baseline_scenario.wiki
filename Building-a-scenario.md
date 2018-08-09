If running for the entire population, run on server (ifalik, pikelot, etc.)

## Raw input data
The raw scenario input data is located at

   `/nas/ivtmatsim/scenario/raw_input`

Eventually, there we should have microcensus etc., but right now it is the initial population from Kirill. These files are also generated, the "bare" raw data sources can be found on subversion: 

https://repos2.ivt.ethz.ch/svn/ivt_studies/trunk/baseline2010/

There you can also find the generated populations by Kirill Müller. The directory on NAS also contains additional files, like distributions and quantiles for the location assignment procedure. Eventually, this should also all be streamlined so that they only use the microcensus as an input.

## Making the config
Start by running MakeSwitzerlandScenarioConfig and give as an argument the json file (ex. switzerland_make_config.json) you want to output. You should get something like:

{  
  "inputPath" : null,  
  "outputPath" : null,  
  "inputDownsampling" : 1.0,  
  "outputScenarioScale" : 1.0,  
  "numberOfThreads" : 0,  
  "prefix" : "switzerland_",  
  "performIterativeLocationChoice" : false  
}