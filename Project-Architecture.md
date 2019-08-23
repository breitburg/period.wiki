In the **0.0.4** release we introduce project architecture. This is a description about file structure and other things.

First of all you need to create new project. Follow the instructions at [Command Line Tool](https://github.com/breitburg/period/wiki/Command-Line-Tool) wiki page.

Sample project architecture looks like this:
- `package.json`  - Project configuration file. Contains all properties of your project includes name, description and dependencies.
- `src/` - Directory witch contains source code if your project.
    - `__init__.py` - Initial script of your project
- `resources/` - Directory witch contains all project\`s resources (images, maps and other)

### Configuration File

Configuration file (`package.json`) of project contains all information about your project.

```json
{
   "name":"hello_world",
   "author":"Professional programmer",
   "version":"1.0.0",
   "keywords":[
      "period-app"
   ],
   "dependencies":{

   },
   "period":{
      "displayName":"hello_world",
      "uuid":"11caff838c296a4958cfacba99402296",
      "sdkVersion":"1",
      "watchapp":{
         "watchface":false
      },
      "resources":{
         "media":[

         ]
      }
   }
}
```