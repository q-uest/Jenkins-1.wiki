Example 1:

This example demonstrates how to list out Nexus repositories and their Docker images in there while running the pipeline job in Jenkins. The job has to fetch those list of Nexus repos and based on the value chosen, it has to list out the available images. The repo/image are to be configured as active/reactive  parameters in the pipeline job. 


```
def sout = new StringBuffer(), serr = new StringBuffer()

# Execute the shell script, if it is present
###########
def proc ='/opt/repo.sh'.execute()

# Wait for the completion of this script (defined as proc) and Do NOT proceed further
############
proc.waitFor()       


# Store output,exitcode & error text
###############
def output = proc.in.text
def exitcode= proc.exitValue()
def error = proc.err.text


# Print if there is any error and return exitcode only, else the tokenized (space separated values printed in new line) output to display in Jenkins 
#####################

if (error) {
    println "Std Err: ${error}"
    println "Process exit code: ${exitcode}"
    return exitcode
}
return output.tokenize()
```


The called script "repo.sh" would have only the below line:

```
curl -s http://<Nexus URL>/service/rest/v1/repositories |jq '.[] | select ( .format == "docker" ) | .name  '| sed 's/"//g' 

```

The image list is produced by the below groovy script and image.sh based on the repo selected in the job -


```
def sout = new StringBuffer(), serr = new StringBuffer()
def proc ="/opt/images.sh ${repo}".execute()
proc.waitFor()       

def output = proc.in.text
def exitcode= proc.exitValue()
def error = proc.err.text

if (error) {
    println "Std Err: ${error}"
    println "Process exit code: ${exitcode}"
    return exitcode
}
return output.tokenize()

```



The image.sh looks like below:

```
count=(curl -s -u <nexus_id:password> http://<Nexus URL>/service/rest/v1/search?repository=${1} |jq '.[] | jq '.items[].name' | wc -l)

if [ $count -eq 0 ]
then
  echo "No-Images"
else
 curl -s -u <nexus_id:password> http://<Nexus URL>/service/rest/v1/search?repository=${1} |jq '.[] | jq '.items[].name'| sed 's/"//g' 
fi

 

```
=======