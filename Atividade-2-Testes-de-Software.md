# Decisões e condições de org.jabref.logic.preferences.SearchPreferences.SearchPreferences()


| Decisão (linha) | Condição                                              | Situação para verdadeiro                                                                                                  | Situação para falso                                                                       |
|-----------------|-------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| 19              | `isCaseSensitive == true`                                       | Variavel boolean é true e  exite objeto searchDisplayMode                                                                     | Variavel boolean é false e  exite objeto searchDisplayMode                               |
| 22             | `isRegularExpression == true`                                       | Variavel boolean é true e  exite objeto searchDisplayMode                                                                 | Variavel boolean é false e  exite objeto searchDisplayMode                                                       |
| 25             | `isFulltext == true`                      | Variavel boolean é true e  exite objeto searchDisplayMode                                                                                                               | Variavel boolean é false e  exite objeto searchDisplayMode                                                      |
| 28             | `isKeepSearchString == true`           | Variavel boolean é true e  exite objeto searchDisplayMode        | Variavel boolean é false e  exite objeto searchDisplayModeo           |



| Caso de teste | Entradas                                                                                                                                                                                        | Saídas Esperadas |
|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------|
| 1             | `isCaseSensitive = true;        searchPreferences= searchPreferences.withCaseSensitive(isCaseSensitive);`                                                                     | `true`           |
| 2             | `isRegularExpression = true; searchPreferences= searchPreferences.withRegularExpression(isRegularExpression);`                                                                                                                                                                       | `true`          |
| 3             | ` isFulltext = true;        searchPreferences= searchPreferences.withFulltext(isFulltext);`                                                                               | `true`          |
| 4             | `isKeepSearchString = true; searchPreferences= searchPreferences.withKeepSearchString(isKeepSearchString);`                                                               | `true`          |

![](https://i.imgur.com/NHc0Df8.png)

![](https://i.imgur.com/7AeFBVP.png)

![](https://i.imgur.com/unlcUBb.png)

