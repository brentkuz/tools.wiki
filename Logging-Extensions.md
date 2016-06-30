## Logging Extensions
This is a very straight-forward, but handy static helper class that contains extension methods that I use to aid in logging exceptions. 

**Example:**

Let's say I have a chunk of code that throws and exception like this:

            try
            {
                throw new Exception("Oops!");
            }
            catch (Exception ex)
            {
                //???
            }

I can use the class' extension methods like this to log to the event logs:

            catch (Exception ex)
            {
                ex.LogEvent("application", System.Diagnostics.EventLogEntryType.Error);
            }

Or like this to log to a text document:

            catch (Exception ex)
            {
                ex.LogText("C:\\Some Folder\\Log.txt");
            }
