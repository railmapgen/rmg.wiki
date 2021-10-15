Update the project with colors list and line templates used in rail transit of other cities TODAY !!! 🎉

To begin with, these following information is needed.

## Color

1. City name in English.
2. Line names at least in English, Chinese Simplified, Chinese Traditional and its own language (if applicable).
3. Corresponding rgb line colors in HEX format.
4. Corresponding rgb foreground colors in HEX format.
5. The [ISO 3166-1 alpha-2 country codes](https://en.wikipedia.org/wiki/ISO_3166-1) the city located in.
6. The [ISO 639-1 language codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) and its language name in English if the city name is offically spelled in language other than English, Chinese Simplified, Chinese Traditional.
7. Search the country in [OpenMoji](https://openmoji.org/) and enter the svg format url. (Optional if there is already other cities from this country in this project)

Example:

Baku, a city in Azerbaijan.

1. City name:

    ```
    Baku = 'baku',
    ```

2. Country code, city names in several languages:

    ```
    {
        id: CityCode.Baku,
        country: 'AZ',
        name: {
            en: 'Baku',
            az: 'Bakı',
            zh: '巴库',
        },
    },
    ```

    > The name `Baku` after `CityCode` is exactly what you entered in `1. City name`.

3. Color and foreground color for each line:

    ```
    {
        id: 'red',
        name: {
            [LanguageCode.English]: 'Red Line',
            [LanguageCode.Azerbaijani]: 'Qırmızı xətt',
            [LanguageCode.ChineseSimp]: '红线',
            [LanguageCode.ChineseTrad]: '紅線',
        },
        colour: '#EE1D23',
        fg: MonoColour.black,
    },
    ```

    > Add `fg: MonoColour.black,` if the foreground color need to be black and delte this line if it should be white.

4. The country icon

    Search `Azerbaijan` in `OpenMoji` like this https://openmoji.org/library/#search=Azerbaijan and enter the svg format file.

    ```
    https://openmoji.org/data/color/svg/1F1E6-1F1FF.svg
    ```

## Lines

WORKING IN PROGRESS
