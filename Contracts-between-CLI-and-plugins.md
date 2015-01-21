# The contract
Plugin interfaces with CLI through the following functions:
* Run(cliConnection CliConnection, args []string)
* GetMetadata() PluginMetadata

* CliConnection interface
    * CliCommandWithoutTerminalOutput(args ...string) ([]string, error)
    * CliCommand(args ...string) ([]string, error)

* PluginMetadata struct{} interface
    * Name     string
    * Version  VersionType
    * Commands []Command

* Version struct{} interface
    * Major int
    * Minor int
    * Build int

* Command struct{} interface
    * Name         string
    * Alias        string
    * HelpText     string
    * UsageDetails Usage

* Usage struct{} interface
    * Usage   string
    * Options map[string]string