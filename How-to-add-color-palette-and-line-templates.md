We'd like to have cities around the world be included in the *RailMapGenerator*, but it's time and energy that constrain us. That's why you are here, an enthusiastic and determined contributor who is willing to support the *RailMapGenerator* with **googling**, **wikipediaing**, and **replacing**.

> We do realize that some contributors may find it difficult to visit the websites mentioned above, feel free to use other sources if they are trustworthy.

This will be as simple as possible for contributors without a programming background. And when your contribution is acknowledged by the community, your name and avatar will be displayed on the `help` dialog and the project's `readme`. 🎉

## Color palette

Data for color palettes have moved to its new [home](https://github.com/railmapgen/rmg-palette), check the new [instruction](https://github.com/railmapgen/rmg-palette/wiki/How-to-add-color-palette) and open an issue there if you are interested in contributing the metro line color.

## Line templates

Data for line templates have moved to its new [home](https://github.com/railmapgen/rmg-templates), check the new [instruction](https://github.com/railmapgen/rmg-templates/wiki/How-to-add-line-templates) and open an issue there if you are interested in contributing the line templates.

### Additional scripts for core contributors

Use this Python script to change JSON saves to TS files. Only bare Python 3.6+ installation is required.

Put and run this file in the folder with other JSON saves. Format them with `Prettier` in the VSCode if possible.

```python
import json
import os

filenames = next(os.walk('.'), (None, None, []))[2]
filenames = [filename.split('.')[0] for filename in filenames if filename.endswith('.json')]

for filename in filenames:
    with open(f'{filename}.json', encoding='utf-8') as f_in:
        data = json.load(f_in)
        data = json.dumps(data, indent=4, ensure_ascii=False).split('\n')
        data[0] = f'const params = {data[0]}'
        data[-1] = f'{data[-1]};'
        data.extend(['', 'export default params;'])

    with open(f'{filename}.ts', 'w', encoding='utf-8') as f_out:
        f_out.writelines('{}\n'.format(line) for line in data)

```
