<img src="../../../../.github/art/north.svg" width="18" alt=""> [ITMO](../../../../) &nbsp; / &nbsp; [Programming](../../../) &nbsp; / &nbsp; **Lab 8 · Client**

# Inside the JavaFX client

`JavaFX` &nbsp; `FXML` &nbsp; `CSS` &nbsp; `TCP`

[JavaFxLauncher](src/main/java/client/app/JavaFxLauncher.java) starts [JavaFxApp](src/main/java/client/app/JavaFxApp.java). It accepts a host and a port, defaulting to `localhost` and `5000`.

## Launch

Build and start the matching server using the [Lab 8 guide](../). From the **Lab 8 root**, run the client in another terminal.

```sh
java -jar client/target/client-1.0-SNAPSHOT.jar localhost 5000
```

To compile just this module and its dependencies from that same directory, run `mvn -pl client -am test`.

## Trace the interface

| Task | Where it happens |
| :--- | :--- |
| Enter credentials | [Login layout](src/main/resources/fxml/LoginView.fxml) · [LoginController](src/main/java/client/ui/LoginController.java) |
| Open the dashboard | [Main layout](src/main/resources/fxml/MainView.fxml) · [MainController](src/main/java/client/javafx/MainController.java) |
| Select or edit a band | [Components](src/main/java/client/javafx/components/) · [BandService](src/main/java/client/javafx/network/BandService.java) |
| Reconcile remote updates | [SyncService](src/main/java/client/javafx/sync/SyncService.java) · [AppState](src/main/java/client/ui/AppState.java) |
| Change the presentation | [Styles](src/main/resources/css/) · [UiText](src/main/java/client/ui/i18n/UiText.java) |

The UI has strings for English, Russian, Turkish, Croatian and Ecuadorian Spanish. Compare number and date formatting when switching languages.

---

[← Lab 8](../) · [Programming](../../../)
