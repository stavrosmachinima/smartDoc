# smartDoc
University Project. Java Spring + Python ML

Bob explains how to fill the form, patient fills the form, and score is presented on screen along with required procedure guidelines.

## Bob Explains

![Bob Explains how to fill the form](./pictures/bobExplains.png)

## Scenario 1

![No Heart Attack](./pictures/noHeartAttack.png)

## Scenario 2

![Yes Heart Attack](./pictures/yesHeartAttack.png)

## How it All Works

![How The model Works](./How%20App%20Works%20in%20a%20nutshell.png)


## License

The source code is source-available under the [PolyForm Noncommercial License 1.0.0](LICENSE): free for noncommercial use; commercial use needs written permission.

Text and data mining rights, including for training AI models, are reserved under Article 4(3) of Directive (EU) 2019/790. Commercial AI training needs written permission.

The Maven wrapper (`mvnw`, `mvnw.cmd`, `.mvn/`) is Apache-2.0, as stated in its file headers.

### Data attribution

The files in `src/main/resources/static/data/` are the UCI Heart Disease dataset, **not** covered by the PolyForm license. It is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/):

> Janosi, A., Steinbrunn, W., Pfisterer, M., Detrano, R. (1988). *Heart Disease* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C52P4X

The `Heart.xls` and `reprocessed.hungarian.data` files are derived from it; the trained model `Heart_model.pkl` was fitted on it.
