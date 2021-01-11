## Configuring bot with console hosting

In the case of using console hosting, bot will use `LongPolling` to receive updates.

Sample code:

```csharp

static void Main(string args)
{
    static void Main(string[] args)
        {
            ConfigureLogging();

            ConsoleBotHost consoleBotHost = ConsoleBotHost
                .CreateDefault(args)
                .WithBot(BuildMyBot);

            consoleBotHost.OnBotStarted += (o, e) => Log.Information("Bot has been started.");
            consoleBotHost.OnBotStopped += (o, e) => Log.Information("Bot has been stopped.");

            consoleBotHost.OnUpdateProcessed += (o, e) =>
                Log.Information(
                    $"Update with id {e.ProcessingResult.Update.Id} and {e.ProcessingResult.Update.Type} type has been processed in {e.ProcessingResult.Time}.");

            consoleBotHost.OnErrorOccured += (o, e) =>
                Log.Error(e.Exception, "An error was occured when receiving/processing an update.");

            consoleBotHost.Run();

            while (true)
            {
                System.Console.ReadKey();
                consoleBotHost.Stop();
            }

}



public IBot BuildMyBot(BotConfigurationOptions options)
{


}


```

In this case, your application should start with command line parameters like: `MyBotApp.exe --apiToken Your_Bot_Api_Token --botName YourBotName`.