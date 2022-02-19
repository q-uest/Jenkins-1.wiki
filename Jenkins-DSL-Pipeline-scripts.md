Example 1:

This example demonstrates how to list out Nexus repositories and their Docker images that are available  while running the pipeline job in Jenkins. The job has to fetch those list of Nexus repos and based on the value chose in the pipeline job, it has to list out the available images.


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


# Print if there is any error and return exitcode only, else the tokenized output to display in Jenkins 
#####################

if (error) {
    println "Std Err: ${error}"
    println "Process exit code: ${exitcode}"
    return exitcode
}
return output.tokenize()
```

=======