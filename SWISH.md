# `SWISH` #
[SWISH](http://swish.swi-prolog.org/) is the online version of [SWI-Prolog](http://swi-prolog.org/). You can use it to execute most of Prolog programs in a fancy web-based interface.

## Using `SWISH` environment ##
Another way of executing Prolog code is to create a SWISH notebook ([read more](https://github.com/SWI-Prolog/swish)), which is equivalent to Jupyter environment in Python.

### Running `SWISH` on the lab machines ###
To run `SWISH` on the lab machines you can execute the `swish` command.  
Alternatively, you can first go to `cd /opt/swish/` and then run `swipl run.pl`.  
Both these approaches should start a SWISH server, so now you can open your favourite web browser and go to [`http://localhost:3050/`](http://localhost:3050/).

If you want to create your own notebooks you need to copy the `/opt/swish` directory into your home and run it from there:
```
cp -r /opt/swish ~/
cd ~/swish
swipl run.pl
```

SWISH examples and help are available through its interface.

### Using `SWISH` on your own computer ###
You can also use SWISH on your own machine. For that you need version 7.3.0 or later of SWI-Prolog and the latest edition of [SWISH from GitHub](https://github.com/swi-prolog/swish). Please follow installation instruction from the [repository `readme`](https://github.com/swi-prolog/swish#installation) file.

## Using the course examples ##
If you want to use external code with SWISH the easiest way is to put it in the `examples` directory located in the SWISH root (e.g. `/opt/swish`). 
The additional examples we prepared for COMS30106 are available [here](https://github.com/COMS30106/prolog_intro/archive/master.zip).
You can then access them at `http://localhost:3050/example/name_of_file.pl`
(e.g., [`http://localhost:3050/example/graphviz_intro.swinb`](http://localhost:3050/example/graphviz_intro.swinb)`).