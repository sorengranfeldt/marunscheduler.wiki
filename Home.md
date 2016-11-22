MARunScheduler is a plug-in replacement for Microsoft's MASequencer which is used to automate the order in which management agents are run. MARunScheduler uses input from an XML file, which contains information about the management agents to be sequenced.

The MASequencer from the MIIS 2003 Resource Tool Kit is not compatible with FIM 2010 (64 bit), so you need alternative methods for scheduling run profiles for FIM. I believe in simple solutions and though you of course can write VBScripts or PowerShell scripts to schedule your runs, I like the idea of the old MASequencer. That is why I decided to write a similar tool for FIM2010. MARunScheduler can be run from the local system where the FIM2010 or FIM2010 R2 service is installed through the command-line -

```
marunscheduler /f:<filename>
```

The 'filename' specifies the path of the XML input file which contains the details of the management agents to be sequenced. You can obtain more information on TechNet about how you define and configure Run Profiles.

To learn more, please see [wiki].

_Enjoy,_

_Søren Granfeldt (http://blog.goverco.com)_