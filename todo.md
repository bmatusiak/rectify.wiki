here is a some todo code

```js
function buildPlugin(pluginName, consumes, plugins) {
    plugin.consumes = consumes;
    if (plugin.consumes.indexOf("rectify") == -1) plugin.consumes.push('rectify')
    plugin.provides = [pluginName];
    async function plugin(imports, register) {
        var { rectify } = imports;

        (function imports_to_rectify() {
            plugin.consumes = [];
            plugin.provides = Object.keys(imports);
            async function plugin(_imports, register) {
                await register(null, imports);
            }
            plugins.push(plugin);
        })();

        var app = rectify.build(plugins);
        var exports = {};
        exports[pluginName] = (await app.start()).services;
        await register(null, exports);
    }
    return plugin;
}
```