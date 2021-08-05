The following Code is creating a log file. It will contain error messages and other informations. This is the better Log File Text Format in comparison with the Release 2.1.1 where the Log Feature was introduced.

```csharp
        public void Log(string text, string title)
        {
            try
            {
                if (File.Exists(Application.StartupPath + "\\log.txt"));
                {
                    string prefix = "[" + DateTime.Now + "] ";
                    File.AppendAllText(Application.StartupPath + "\\log.txt", prefix + text + Environment.NewLine);
                }
            } catch { }
        }
```