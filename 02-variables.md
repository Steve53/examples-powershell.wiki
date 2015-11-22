View the [source code](/Steve53/examples-powershell/blob/master/02-variables/variables.ps1)

Run:

    hello-world.ps1

Demonstrates declaring and manipulating variables.

Variable names begin with a dollar sign.

Varaibles are objects (I think), so you can call their methods and
get their properties.

Here's an instance of the
[Int32](https://msdn.microsoft.com/en-us/library/system.int32)
structure:

    $n = 5
    $n.GetTypeCode()
    Int32

    $n.Equals(6)
    False

Here's an instance of the
[String](https://msdn.microsoft.com/en-us/library/system.string.aspx)
clsss:

    $s = "Steve"
    $s.Length
    5

Here's an instance of the
[Double](https://msdn.microsoft.com/en-us/library/system.double)
structure:

    8.3.GetTypeCode()
    Double

### Notes

Constants aqre objects too (I think).

    "Edward".Length
    6

    (5).GetTypeCode()
    Int32

### References

[Scripting with Windows Powershell](https://technet.microsoft.com/en-us/library/bb978526.aspx)


