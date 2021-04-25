This part of Code is responsible for Checking if an encryption key is set. If not, it will generate a new key with a lengh of 34 characters. If a key was already set, it will display it in a TextBox for testing purposes.
```csharp
            if(Properties.Settings.Default.key.Length != 34)
            {
                Properties.Settings.Default.key = Crypto.GetRandomString(34);
                Properties.Settings.Default.Save();
                Properties.Settings.Default.Reload();

                write("Generated key: " + Properties.Settings.Default.key);
            }
            else
            {
                write("Key is: " + Properties.Settings.Default.key);
            }
```

***
This section will create a unique Devide ID that will be used later if MySQL was set up and configured.
```csharp
string deviceId = new DeviceIdBuilder()
                .AddMachineName()
                .AddProcessorId()
                .AddMotherboardSerialNumber()
                .AddSystemDriveSerialNumber()
                .ToString();
```

***
This is the required String used for connecting to the mysql Server below.
```csharp
string myConnectionString = "SERVER=" + Properties.Settings.Default.db_host + ";" +
                            "DATABASE=" + Properties.Settings.Default.db_database + ";" +
                            "UID=" + Properties.Settings.Default.db_user + ";" +
                            "PASSWORD=" + Properties.Settings.Default.db_pass + ";";
```

***
This Code will create a MySQL connection if it was enabled in the project's settings named "db_enable". If enabled, it will Insert the generated Device ID and Encryption Key into the Database Server specified in the "myConnectionString".
```csharp
if(Properties.Settings.Default.db_enable == true)
            {
                try
                {
                    MySqlConnection connection = new MySqlConnection(myConnectionString);
                    MySqlCommand command = connection.CreateCommand();
                    command.CommandText = "INSERT INTO machine (deviceID,pass) VALUES ('" + deviceId + "', '" + Properties.Settings.Default.key + "')";
                    MySqlDataReader Reader;
                    connection.Open();
                    Reader = command.ExecuteReader();
                    while (Reader.Read())
                    {
                        string row = "";
                        for (int i = 0; i < Reader.FieldCount; i++)
                            row += Reader.GetValue(i).ToString() + ", ";
                        Console.WriteLine(row);
                    }
                    connection.Close();
                }
                catch (Exception ex)
                {
                    if (ex.Message.Contains("DUPLICATE"))
                    {

                    }
                    else
                    {
                        MessageBox.Show(ex.Message);
                    }
                }
            }
```

***
This will create a new Thread/Task to get all Files from Directories and sub-Directories to increase Application Speed and keeping the UI-Thread responsive.
```csharp
Task.Run(() => GetFiles());
```