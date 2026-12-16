# Adaxes
Softerra Adaxes custom-command scripts

### Execute scripts in Adaxes
Instead of copy/pasting the contents directly into adaxes, you can have a script repo on the Adaxes host server and invoke the script like this in Adaxes: 

#### Create a new custom command
Always > Run Powershell Script 'example.ps1' for the user
```
Invoke-Expression -Command "C:\Users\svc_adaxes\Git\Adaxes\example.ps1"
```
#### Pass through parameters
You can use the Directory Object Picker so the end user gets a pretty interface to choose the user to run a command on, then you can bind a variable to that user and interact with any target attributes directly rather than prompting for them. 

*param-user - Directory Object Picker*
```
IF ("%param-user%") {
  $user = $Context.BindToObjectByDN("%param-user%")
  $upn = $user.Get("userprincipalname")

  $Context.LogMessage("User: $($upn), "Information")

  $command =  "C:\Users\svc_adaxes\Git\Adaxes\example.ps1" + " -upn `$upn"
} ELSE {
  $command =  "C:\Users\svc_adaxes\Git\Adaxes\example.ps1" + " -upn `$null"
}

Invoke-Expression $command
```
