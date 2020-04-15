# How to deploy package to Nuget testing environment

`nuget.exe push Cake.ApiReference.Uploader.1.3.0.nupkg -ApiKey [KEY] -Source https://int.nugettest.org/ -Verbosity Detailed`

# How to deploy package to Nuget production environment
`nuget.exe push Cake.ApiReference.Uploader.1.3.0.nupkg -ApiKey [KEY] -Source https://nuget.org/ -Verbosity Detailed`