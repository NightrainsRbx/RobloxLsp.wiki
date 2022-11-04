Plugins are a powerful feature that can be used to modify how the language server works.

## Setup

1. Create a .lua file for the plugin, you can create it anywhere.
2. Set `robloxLsp.runtime.plugin` to the path of that file, you can use an absolute or relative path.
3. For better debugging, set `robloxLsp.develop.enable` to `true`, only use it while developing the plugin.
4. Define a global function in the plugin file with the name of an event, it will be called when the event triggers.
## Events
### OnSetText
Called before parsing the text of a file into an ast, must return a list of replacements or a string as a complete replacement of the text.
```lua
-- uri - The URI of the source file
-- text - The source text
function OnSetText(uri: string, text: string) -> string | {
    {
        -- The number of bytes at the beginning of the replacement
        start: number,
        -- The number of bytes at the end of the replacement
        finish: number,
        -- Text replacement
        text: string
    }
}
```
#### Example
```lua
function OnSetText(uri, text)
    local diffs = {}
    diffs[#diffs+1] = {
        start  = 1,
        finish = 4,
        text   = '',
    }

    for localPos, colonPos, typeName, finish in text:gmatch '()local%s+[%w_]+()%s*%:%s*([%w_]+)()' do
        diffs[#diffs+1] = {
            start  = localPos,
            finish = localPos - 1,
            text   = ('---@type %s\n'):format(typeName),
        }
        diffs[#diffs+1] = {
            start  = colonPos,
            finish = finish - 1,
            text   = '',
        }
    end

    return diffs
end
```
![image](https://github.com/sumneko/vscode-lua/raw/master/images/plugin-diff.gif?raw=true)
