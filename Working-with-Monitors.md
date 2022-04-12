## Finding Manual Reset monitors
***Manual reset monitors*** in your scom environment is a headache to manage. Using the below ***PowerShell*** line you can quickly discover the bad boys in your environment. Once found put them in your company knowledge. ***Manual reset monitors never go green**** until you reset them.

```PowerShell
Get-SCOMMonitor | Where {$_.OperationalStateCollection.Name -contains 'ManualResetEventRaised'} 
```