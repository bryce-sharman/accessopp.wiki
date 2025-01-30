# Calculate travel time matrices using *Valhalla*


Valhalla is run using Docker








### Instantiate Valhalla travel time computer

custom_files_path: Volume mount used to transfer files to and from the Docker container.


```python
vttc = ValhallaTravelTimeComputer(custom_files_path=custom_files_path)
```


Docker Desktop must be running.


# Download elevation data 

**Complete me!**

Here's the link to a file, but add description

https://elevation-tiles-prod.s3.us-east-1.amazonaws.com/skadi/N44/N44W078.hgt.gz
