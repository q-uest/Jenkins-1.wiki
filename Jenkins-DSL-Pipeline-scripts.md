Example !:


```
def sout = new StringBuffer(), serr = new StringBuffer()

# Execute the shell script, if it is present
###########
def proc ='/opt/repo.sh'.execute()

# Wait for the completion of this script (defined as proc) and Do NOT proceed further
############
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

=======