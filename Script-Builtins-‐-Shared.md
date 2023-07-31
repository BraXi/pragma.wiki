This is the overview of SHARED script builtin functions provided by engine which can be used in all QC programs (client/server)


***

``void print(string s)``

Prints text to console
***

``void dprint(string s)``

Prints text to console when developer mode is enabled (cvar ``developer 1`` must be set)

***
``void resetrunaway()``

Resets the ``infinite loop error`` counter, this should be used in heavy functions that do a lot of operations and accidentally trigger this error.

***

``void traceon()``

Enable script execution trace, code you want to trace should be between ``traceon()`` and ``traceoff()``. The stack trace will be printed to console after QC program has ended execution. ``developer 1`` must be set to use this.
***

``void traceoff()``

Stops tracking program execution, see ``traceon()``. ``developer 1`` must be set to use this.
***

``void crash()``

Hard crashes engine, useful for debugging (legends say). ``developer 1`` must be set to use this.
***

``void printstack()``

Prints script stack execution to console. ``developer 1`` must be set to use this.
***


``void localcmd(string str)``

Executes string in local command buffer, an example could be ``localcmd("name player; reconnect\n");``
***

``float argc()``

Returns arguments count of a command, this is used in `ClientCommand` and `ServerCommand` functions.
***

``string argv(float idx)``

Returns argument number `idx` as a string, this is used in ``ClientCommand`` and ``ServerCommand`` functions.
***

``float cvar(string str)``

Returns cva value as float
***

``string cvarstring(string str)``

Returns cvar value as string
***

``void cvarset(string str, string val)``

Sets value of a local cvar, this will not change cvars flagged as `CVAR_ROM`.
***

``void cvarforceset(string str, string val)``

Sets value of a local cvar, this will change even cvars marked as `CVAR_ROM`, be very careful
***.

string ftos(float f) = #15; // both
string vtos(vector v1) = #16; // both
float rint(float val) = #17; // both
float(float val) floor(float val) = #18; // both
float(float val) ceil(float val) = #19; // both
float(float val) sin(float val) = #20; // both
float(float val) cos(float val) = #21; // both
float(float val) sqrt(float val) = #22; // both
vector(vector in) normalize(vector in) = #23; // both
float(vector in) vlen(vector in) = #24; // both
float(vector in) vectoyaw(vector in) = #25; // both
float(vector in) vectoangles(vector in) = #26; // both
float random() = #27; // both

