We'd like to have cities around the world to be included in the *RailMapGenerator*, but it's time and energy that constrain us. That's why you are here, an enthusiastic and determined contributor who is willing to support the *RailMapGenerator* with **googling**, **wikipediaing**, and **replacing**.

This will be as simple as possible for contributors without a programming background. And when your contribution is acknowledged by the community, your name and avatar will be displayed on the `info` panel and the project's `readme`. 🎉

## Color palette

1. Data source where you get these colors.
2. City name in English.
3. Line names in English, and their own language (if applicable).
4. Corresponding rgb line colors in HEX format.
5. Corresponding rgb foreground colors in HEX format.
6. The [ISO 3166-1 alpha-2 country codes](https://en.wikipedia.org/wiki/ISO_3166-1) the city is located in.
7. The [ISO 639-1 language codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) and its language name in English if the city name is officially spelled in a language other than English.
8. The country icon in svg format from [OpenMoji](https://openmoji.org/). (Optional if there are already other cities from this country in this project.)

### Step by step procedure

Baku, a city in Azerbaijan.

1. Data source:

    ```
    Wikipedia https://en.wikipedia.org/wiki/Baku_Metro
    Official website http://www.metro.gov.az/en/
    ```

    > As precise as it could be. 😄

    > Feel free to leave the Wikipedia link blank if you find any difficulties in visiting this website.

2. City name:

    ```
    Baku = 'baku',
    ```

3. ISO language name and its `639-1` language code, if applicable:

    ```
    Azerbaijani = 'az',
    ```

    > See [ISO 639-1 language codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes).

4. Country code and city names in several languages:

    ```
    {
        id: CityCode.Baku,
        country: 'AZ',
        name: {
            en: 'Baku',
            az: 'Bakı',
            'zh-Hans': '巴库',
            'zh-Hant': '巴庫',
        },
    },
    ```

    > The name `Baku` after `CityCode` is exactly what you entered in `2. City name`.

    > For the `country` field, see [ISO 3166-1 alpha-2 country codes](https://en.wikipedia.org/wiki/ISO_3166-1).

    > The `az` in `name` field is exactly what you entered in `3. English name of the language and its language code`.

5. Color and foreground color for each line:

    ```
    {
        id: 'red',
        name: {
            en: 'Red Line',
            az: 'Qırmızı xətt',
            'zh-Hans': '红线',
            'zh-Hant': '紅線',
        },
        colour: '#EE1D23',
        fg: MonoColour.black,
    },
    ```

    > Add `fg: MonoColour.black,` if the foreground color needs to be black, and remove this line if it should be white.

    > The `az` in `name` is exactly what you entered in `3. English name of the language and its language code`.

6. The country icon

    Optional if there are already other cities from this country in this project.

    Search `Azerbaijan` in `OpenMoji` like this https://openmoji.org/library/#search=Azerbaijan and paste the svg format url.

    ```
    https://openmoji.org/data/color/svg/1F1E6-1F1FF.svg
    ```

### Example

Sankt Peterburg, a city in Russia.

```
1. Data source:
Wikipedia: http://en.wikipedia.org/wiki/Saint_Petersburg_Metro
Official website: http://www.metro.spb.ru/

2. City name:
SanktPeterburg = 'sanktpeterburg',

3. ISO language name and its `639-1` language code, if applicable:
Russian = 'ru',

4. Country code and city names in several languages:
{
    id: CityCode.SanktPeterburg,
    country: 'RU',
    name: {
        en: 'Sankt-Peterburg',
        ru: 'Санкт-Петербург',
        'zh-Hans': '圣彼得堡',
        'zh-Hant': '聖彼得堡',
    },
},

5. Color and foreground color for each line:
{
    id: 'spg1',
    name: {
        en: 'Line 1',
        ru: 'Линия 1 ',
        'zh-Hans': '1号线',
        'zh-Hant': '1號線',
    },
    colour: '#D51D2E',
},
{
    id: 'spg2',
    name: {
        en: 'Line 2',
        ru: 'Линия 2 ',
        'zh-Hans': '2号线',
        'zh-Hant': '2號線',
    },
    colour: '#177ECE',
},

6. The country icon
https://openmoji.org/data/color/svg/1F1EE-1F1F3.svg
```

## Line templates

Adding line templates can't be any easier.

1. Work on your line on the webpage.

2. Save it from `FILE` -> `Save As JSON`.

3. Open it in any text editor you like.

4. Add `const params = ` in the beginning.

5. Append 
    ```
    ;
    
    export default params;
    ```
    to the end.

6. Save it and upload it in the issue comments.

7. Prepare the name of the line.

    ```
    shmetro: [
        {
            filename: 'sh1',
            name: {
                en: 'Line 1',
                'zh-Hans': '1号线',
                'zh-Hant': '1號線',
            },
        },
        {
            filename: 'sh2',
            name: {
                en: 'Line 2',
                'zh-Hans': '2号线',
                'zh-Hant': '2號線',
            },
        },
        ...
    ],
    ```

    > `shmetro` is the abbreviation of the metro. (Shanghai Metro for this case.)

    > `sh1` after `filename` is the file name of the previously uploaded text file. (We recommend an abbreviation of the city and its line number.)

    > Line name in different languages.

8. Open an issue with text in step 7 and line text files uploaded in the body.
