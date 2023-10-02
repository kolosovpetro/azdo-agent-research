# azure-pipelines-agent-research

Research on azure pipelines agent configuration

## Docs

- https://trello.com/c/oZ7OHrjn
- https://github.com/microsoft/azure-pipelines-agent/blob/master/docs/jobdirectories.md
- https://learn.microsoft.com/en-us/azure/devops/pipelines/build/variables?view=azure-devops&tabs=yaml
- https://itnext.io/how-to-create-and-configure-azure-devops-pipelines-agent-88848763f109
- https://gist.github.com/kolosovpetro/4e30443a9bd1e3303977ab86df5ae79d

## Install azure pipelines agent

- https://github.com/microsoft/azure-pipelines-agent
- https://gist.github.com/kolosovpetro/4e30443a9bd1e3303977ab86df5ae79d

## File system

![variables](./img/file_system.png)


## Variables

|   |                                |                                                                                                        |                               |                    |                  |                                   |
|---|--------------------------------|--------------------------------------------------------------------------------------------------------|-------------------------------|--------------------|------------------|-----------------------------------|
| # | Variable                       | Description                                                                                            | Linux MSHosted                | Windows MSHosted   | Linux SelfHosted | Windows SelfHosted                |
| 1 | Agent.BuildDirectory           | The local path on the agent where all folders for a given build pipeline are created                   | /home/vsts/work/1             | D:\a\1             |                  | C:\azagent\A5\_work\1             |
| 2 | System.DefaultWorkingDirectory | The local path on the agent where your source code files are downloaded                                | /home/vsts/work/1/s           | D:\a\1\s           |                  | C:\azagent\A5\_work\1\s           |
| 3 | Build.ArtifactStagingDirectory | The local path on the agent where any artifacts are copied to before being pushed to their destination | /home/vsts/work/1/a           | D:\a\1\a           |                  | C:\azagent\A5\_work\1\a           |
| 4 | Build.BinariesDirectory        | The local path on the agent you can use as an output folder for compiled binaries                      | /home/vsts/work/1/b           | D:\a\1\b           |                  | C:\azagent\A5\_work\1\b           |
| 5 | Common.TestResultsDirectory    | Directory where test results are stored                                                                | /home/vsts/work/1/TestResults | D:\a\1\TestResults |                  | C:\azagent\A5\_work\1\TestResults |
| 6 | System.Debug                   | configures verbose logs for all runs                                                                   |                               |                    |                  |                                   |
| 7 | Environment.Name               | Name of the environment targeted in the deployment job (YAML pipelines)                                |                               |                    |                  |                                   |
| 8 | Release.EnvironmentName        | Name of the environment targeted in the deployment job (UI pipelines)                                  |                               |                    |                  |                                   |

![variables](./img/variables.png)