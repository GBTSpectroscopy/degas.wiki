This uses Rosolowsky's approach to analysis.

Create environment variables:

```
export DEGASDIR=/lustre/cv/users/akepley/degas/reduction
export GBTWEATHER=/lustre/cv/users/akepley/degas/reduction/GBTWeather/
export MASKDIR=/lustre/cv/users/akepley/degas/reduction/masks
export OTHERDATA=/lustre/cv/users/akepley/degas/ancillary_data
```

I put them in a text file called `environ_var.sh` and `source environ_var.sh` that text file to get the variables.

The analysis scripts are in degas/scripts in this repository. 