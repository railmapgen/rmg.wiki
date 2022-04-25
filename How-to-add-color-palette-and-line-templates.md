We'd like to have cities around the world be included in the *RailMapGenerator*, but it's time and energy that constrain us. That's why you are here, an enthusiastic and determined contributor who is willing to support the *RailMapGenerator* with **googling**, **wikipediaing**, and **replacing**.

> We do realize that some contributors may find it difficult to visit the websites mentioned above, feel free to use other sources if it is trustworthy.

This will be as simple as possible for contributors without a programming background. And when your contribution is acknowledged by the community, your name and avatar will be displayed on the `help` dialog and the project's `readme`. 🎉

## Color palette

Data for color palettes have moved to its new [home](https://github.com/railmapgen/rmg-palette), check the new [instruction](https://github.com/railmapgen/rmg-palette/wiki/How-to-add-color-palette) and open an issue there if you are interested in contributing the metro line color.

## Line templates

Adding line templates can't be any easier.

1. Work on your line on the webpage.

2. Save it from `Downloads` -> `Configuration file`.

3. Packages them to a compressed file and upload it in the issue comments.

4. Prepare the name of the metro.

   ```
    saopaulometro = 'saopaulometro',
   ```

    > `saopaulometro` is the abbreviation of the metro. (São Paulo Metro for this case.)

   ```
    {
        id: CompanyCode.saopaulometro,
        name: {
            en: 'São Paulo Metro',
            pt: 'Metrô de São Paulo',
            'zh-Hans': '圣保罗地铁',
            'zh-Hant': '聖保羅地鐵',
        },
    },
   ```

    > `saopaulometro` after the `CompanyCode` is exactly what you texted above.

    > Line names in English, and their own language (mandatory if applicable), and any more if you like (optional).

    > `pt` is Portuguese's 639-1 language code, see [ISO 639-1 language codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) for more details.

5. Prepare the name of the lines.

    ```
    saopaulometro: [
        {
            filename: 'sp1',
            name: {
                en: 'Line 1',
                pt: 'Linha 1',
                'zh-Hans': '1号线',
                'zh-Hant': '1號線',
            },
        },
        {
            filename: 'sp2',
            name: {
                en: 'Line 2',
                pt: 'Linha 2',
                'zh-Hans': '2号线',
                'zh-Hant': '2號線',
            },
        },
        ...
    ],
    ```

    > `saopaulometro` is the abbreviation of the metro. (São Paulo Metro for this case.)

    > `sp1` after `filename` is the file name of the previously uploaded JSON file. (We recommend an abbreviation of the city and its line number.)

    > Line names in English, and their own language (mandatory if applicable), and any more if you like (optional).

6. [Open an issue](https://github.com/railmapgen/rmg/issues/new) with text in steps 4 and 5 and a compressed file with JSON lines.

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
