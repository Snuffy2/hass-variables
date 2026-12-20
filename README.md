# Repository Coverage

[Full report](https://htmlpreview.github.io/?https://github.com/Snuffy2/hass-variables/blob/python-coverage-comment-action-data/htmlcov/index.html)

| Name                                           |    Stmts |     Miss |   Branch |   BrPart |   Cover |   Missing |
|----------------------------------------------- | -------: | -------: | -------: | -------: | ------: | --------: |
| custom\_components/variable/\_\_init\_\_.py    |      192 |        1 |       82 |        7 |     97% |184-\>186, 186-\>188, 306, 346-\>345, 502-\>504, 524-\>526, 526-\>530 |
| custom\_components/variable/binary\_sensor.py  |      160 |       22 |       60 |       12 |     84% |94-98, 133, 169, 210, 213-218, 232-235, 242-243, 254-257, 264-265, 331, 340-346, 360 |
| custom\_components/variable/config\_flow.py    |      436 |       14 |      154 |       10 |     96% |208-210, 274, 279, 595-\>598, 673, 712, 877, 880-\>879, 882, 1039, 1243-1244, 1470-\>1472, 1476-1478 |
| custom\_components/variable/const.py           |       48 |        0 |        0 |        0 |    100% |           |
| custom\_components/variable/device.py          |       52 |        0 |       18 |        1 |     99% | 154-\>150 |
| custom\_components/variable/device\_tracker.py |      181 |        6 |       68 |        5 |     96% |107-111, 162, 204, 267-268, 349-\>351, 406-\>408 |
| custom\_components/variable/helpers.py         |      258 |        1 |      126 |        1 |     99% |       569 |
| custom\_components/variable/sensor.py          |      220 |       19 |       84 |       10 |     90% |184, 224-225, 249-250, 280, 290-292, 299-303, 334-335, 362-\>364, 379-\>381, 429-435, 524, 532 |
| **TOTAL**                                      | **1547** |   **63** |  **592** |   **46** | **95%** |           |


## Setup coverage badge

Below are examples of the badges you can use in your main branch `README` file.

### Direct image

[![Coverage badge](https://raw.githubusercontent.com/Snuffy2/hass-variables/python-coverage-comment-action-data/badge.svg)](https://htmlpreview.github.io/?https://github.com/Snuffy2/hass-variables/blob/python-coverage-comment-action-data/htmlcov/index.html)

This is the one to use if your repository is private or if you don't want to customize anything.

### [Shields.io](https://shields.io) Json Endpoint

[![Coverage badge](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/Snuffy2/hass-variables/python-coverage-comment-action-data/endpoint.json)](https://htmlpreview.github.io/?https://github.com/Snuffy2/hass-variables/blob/python-coverage-comment-action-data/htmlcov/index.html)

Using this one will allow you to [customize](https://shields.io/endpoint) the look of your badge.
It won't work with private repositories. It won't be refreshed more than once per five minutes.

### [Shields.io](https://shields.io) Dynamic Badge

[![Coverage badge](https://img.shields.io/badge/dynamic/json?color=brightgreen&label=coverage&query=%24.message&url=https%3A%2F%2Fraw.githubusercontent.com%2FSnuffy2%2Fhass-variables%2Fpython-coverage-comment-action-data%2Fendpoint.json)](https://htmlpreview.github.io/?https://github.com/Snuffy2/hass-variables/blob/python-coverage-comment-action-data/htmlcov/index.html)

This one will always be the same color. It won't work for private repos. I'm not even sure why we included it.

## What is that?

This branch is part of the
[python-coverage-comment-action](https://github.com/marketplace/actions/python-coverage-comment)
GitHub Action. All the files in this branch are automatically generated and may be
overwritten at any moment.