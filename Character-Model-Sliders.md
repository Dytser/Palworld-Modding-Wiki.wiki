# Character Model Sliders
For a while now it wasnt clear how the models handle the different shape sliders we can adjust at the start of the game. But after some research done on the discord its found out that shapekeys is whats controlling this.  
However the downside is that despite now knowing whats controlling them, it would seem like the export from F model or importer into blender breaks these. So they have to be recreated.

### Whats controlling it?
In order to make shapekeys work you have to manually add these in blender.  
For each body bone there is a max and a min shapekey controlling what happens when you go above or below 50% in the sliders.  
If you want to to function for both lower values and higher than 50% you need to edit both.  


# Inside Blender 

## Shape Key Groups
### Maximum groups
| Body part | Shapekey name |
| --- | --- | 
| Body | BS_Torso_max |
| Legs | BS_Leg_max |
| Arms | BS_Arm_max |
### Minimum Sliders
| Body part | Shapekey name |
| --- | --- | 
| Body | BS_Torso_min |
| Legs | BS_Leg_min |
| Arms | BS_Arm_min |

## Adding Shapekeys
Select your model and go to the data tab.  
look beneath vertex groups section and click the + icon in the shapekeys

### Export
When exporting to FBX ensure you toggle on "Tangent Space" inside the Geometry section  
You can re import into blender again to double check that your shapekeys are intact before continuing into unreal.  
![Credit goes to DankDC for image and tip](https://cdn.discordapp.com/attachments/1199074455528407060/1201044710635094066/image.png?ex=65c8630d&is=65b5ee0d&hm=1362f5e2ec75e0de01a8696269f2ccc4bf27286a442d3c7b7f5c1ffc3dfd740e&)

Research Contributed by:  
FrancisLouis