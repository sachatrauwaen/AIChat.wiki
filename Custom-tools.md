You can create custom tools by creating a class library (dll) with a class for each tool.
You can copy the dll to your bin folder or create a dnn install package.

The class need to implement interface [Satrabel.AIChat.Tools.IAIChatTool](https://github.com/sachatrauwaen/AIChat/blob/master/AIChat/Tools/IAIChatTool.cs)

```
public interface IAIChatTool
    {
        string Name { get; }

        string Description { get; }

        bool ReadOnly { get; }

        string RulesFolder { get; }

        MethodInfo Function { get; }
    }
```

Name : Name of the tool
Description : Description of the tool, used by AI to determine what the tool does
ReadOnly : True , if the tool dous not make change to the system
RulesFolder : Optional. Folder containing .md files with rules specific to this tool. global.md is used automatically is the tool is activated.
Function : Is the method that will be executed when AI decide to execute the tool. Best is to return a string and parameters names need to easy to understand. For int parameters, use Int64.

[Example for OpenContent](https://github.com/sachatrauwaen/OpenContentAICHat)