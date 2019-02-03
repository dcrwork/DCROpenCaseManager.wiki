# DCR Open Case Manager - Configuration
DCR Open Case Manager can be configured in various ways:
* Web.config
* Instruction pages
* Localization

## Web.config
Web.config contain a set of parameters in the appSettings area:

The settings are:
* DCRActiveRepository - the location of the DCR Active Repository, typically https://repository.dcrgraphs.net
* DCRActiveRepositoryUser - the service user accessing graphs
* DCRActiveRepositoryUserPassword - the password of the service user
* UseProcessEngine - true or false
** if true DCR Open Case Manager use the process engine on premise and you need the obtain the engine from DCR Solutions.
** if false DCR Open Case Manager use DCR Active Repository

