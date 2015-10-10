Here is a basic setup for using FxIconics in a JavaFX project that uses FXML views.

View:
```
...

<Label fx:id="user"/>

...
```

Controller:
```
    @FXML
    private Label user;

    @Override
    public void initialize(URL location, ResourceBundle resources) {
        Font font = FxIconics.getAwesomeFont(24);
        user.setFont(font);
        user.setText(FxFontAwesome.Icons.faw_user.toString());
    }
```