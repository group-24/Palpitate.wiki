###Documentations
openSMILE's [website](http://www.audeering.com/research/opensmile) provides details and a [book](http://www.audeering.com/research-and-open-source/files/openSMILE-book-latest.pdf) about everything about itself.

###Basic Input and Output
The openSMILE toolkit extract features from audio using the command
> ./SMILExtract −C {config file} −I {input wav file} -O {output csv file}.

For our project, we will be using the config file used in the following [paper](http://mediatum.ub.tum.de/doc/1189701/948196.pdf).
> ./SMILExtract −C config/IS11_speaker_state.conf −I {input wav file} -O {output csv file}.

###Config files
Configure the config file config/IS11_speaker_state.conf to set the frame sizes (time slicing).
This is done by searching "frameMode", changing each "frameMode = full" to "frameMode = fixed" if it hasn't been done so. Then change each of the frameSize and frameStep that corresponds to each frameMode to a desired value. It's best for the both of them to have the same value. 