## Saving  
- Invoking a data save: `Save(string filename, string data, ulong server, int linenumber)`    
- Explanation of variables:
  - `filename`: name of the file (without the extension)
  - `data`: the data you want to be saved to a specific line
  - `server`: ID of the server you're saving data to
  - `linenumber`: the line where you're saving data -- line numbers start at `1`
- Saving multiple lines of data at a time isn't possible, you must call the method several times.

## Loading
- Invoking a data load: `Load(string filename, ulong server, int line)`
- This returns a `string`, as you should expect.
- Explanation of variables:
  - `filename`: name of the file (without the extension)
  - `server`: ID of the server you're loading data from
  - `line`: the line you want to load data from -- line numbers start at `1`


## Misc.

Miscellaneous things such as data storage formats.

- By default, data is saved in the `run-directory/server-id` folder. This can be changed in the `Program.cs` file.

### Format of `data.txt`  
```md
ulong # ID of the channel where Mini TWOWs are enabled
int # Mini TWOW status
int # Current Mini TWOW round
```

#### Mini TWOW Statuses
- 0: no game
- 1: game started, waiting for players
- 2: game started, waiting for prompt
- 3: prompt submitted, waiting for players to submit entries
- 4: players submitted, waiting for voting
- 5: quick intermission to display results, go back to 2, increase round number
- 100: failed to parse line from data file which means `+prepare` needs to be run again

### Voting format
*This info hasn't been decided on yet and will likely change in the future.*  
The votes a user gives out will be stored in `[user-id]-votes.txt`. It will be stored using this format:
```
vote-1
vote-2
vote-3
vote-4
...
vote-10
```