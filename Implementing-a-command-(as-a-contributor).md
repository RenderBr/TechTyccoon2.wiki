Okay... so you want to help the project out by contributing some code and you had a good idea for a command! Here is how you would go about implementing one. Now, here is the ICommand interface file:

```csharp
public interface ICommand
    {
        public string Name { get; set; }
        public string Description { get; set; }
        public List<string> Aliases { get; set; }

        public string Usecase { get; set; }

        public void Execute(List<string> args = null)
        {
            Utils.SendError("This command has not yet been implemented!");
        }
    }
```

As you can see, a command needs a `Name`, `Description`, `List<string> Aliases`, `Usecase` and a method called `Execute`.

`Name` and `Description` are fairly self-explanatory. Implement the name of the command, along with a short description on how it works.

`Aliases` is a list of strings that can trigger the command, when input by the user.

`Usecase` is a quick example string on how to use the command. This is important for if the command has extra arguments the command depends on. Put mandatory parameters in [] and optional ones in ().

The `Execute` method can really do, modify, and read anything within the project, as long as the reference is public. If unimplemented in the command, you will see that default message there when input into the console.

Make a class using type ICommand, put it into the Commands folder. Here is an example of the built-in help command:

```csharp
    public class HelpCommand : ICommand
    {
        public string Name { get; set; } = "Help";
        public string Description { get; set; } = "Retrieves a list of all commands and their usecase.";
        public string Usecase { get; set; } = "help (command)";

        public List<string> Aliases { get; set; } = new List<string>()
        {
            "help",
            "commands",
            "?"
        };
        
        public void Execute(List<string> args = null)
        {
            if(args.Count == 2)
            {
                var cmd = CommandHandler.CmdList.FirstOrDefault(x => x.Aliases.Contains(args[1]));
                Utils.SendCustom($"'{cmd.Name}': {cmd.Description}", breakline:false);
            }
            else
            {
                Utils.SendCustom("List of useable commands: ", ConsoleColor.Yellow);
                foreach (ICommand cmd in CommandHandler.CmdList) {
                    Utils.SendCustom($"{cmd.Name} - {cmd.Description} // how to use: {cmd.Usecase}", breakline: false);
                }
                
            }
        }
    }
```

After implementing the new Class, we can actually implement it into the program by doing the following steps within `CommandHandler.cs`

1. Implement the newly created class as an object within the Commands class inside CommandHandler.cs
```csharp
   public static class Commands
        {
            public static ClearCommand Clear = new ClearCommand();
            public static HelpCommand Help = new HelpCommand();
            public static ProgressCommand Progress = new ProgressCommand();
            public static SearchCommand Search = new SearchCommand();
            public static TimeCommand Time = new TimeCommand();
            public static TopCommand Top = new TopCommand();
            public static ActiveCommand Active = new ActiveCommand();
            public static RecordsCommand Records = new RecordsCommand();
            public static YOURCOMMANDCLASS YOURS = new YOURCOMMANDCLASS();
        }
```

2. Add reference of newly created object within Commands class to CmdList 
```csharp
 public static List<ICommand> CmdList = new List<ICommand>() {
            Commands.Clear,
            Commands.Help,
            Commands.Progress,
            Commands.Search,
            Commands.Time,
            Commands.Top,
            Commands.Active,
            Commands.Records,
            Commands.YOURCOMMANDGOESHERE
        };
```