@Grab('org.openjfx:javafx-controls:17.0.2')
import javafx.application.Application
import javafx.scene.Scene
import javafx.scene.control.TextArea
import javafx.scene.layout.Pane
import javafx.stage.Stage

class MovableTextApp extends Application {

    @Override
    void start(Stage stage) {
        def root = new Pane()
        root.style = "-fx-background-color: black;"  // black square background

        // Create multiple text areas
        def texts = [
            "Hello World!",
            "Drag me around.",
            "Copy me too!"
        ]

        texts.eachWithIndex { txt, i ->
            def textArea = new TextArea(txt)
            textArea.editable = false
            textArea.wrapText = true
            textArea.layoutX = 50
            textArea.layoutY = 50 + i * 80  // stagger positions

            // Add drag behavior
            textArea.onMousePressed = { e ->
                textArea.userData = [e.sceneX - textArea.layoutX,
                                     e.sceneY - textArea.layoutY] as double[]
            }

            textArea.onMouseDragged = { e ->
                def offset = textArea.userData as double[]
                textArea.layoutX = e.sceneX - offset[0]
                textArea.layoutY = e.sceneY - offset[1]
            }

            root.children.add(textArea)
        }

        def scene = new Scene(root, 400, 400)
        stage.scene = scene
        stage.title = "Groovy Movable Text Demo"
        stage.show()
    }

    static void main(String[] args) {
        launch(MovableTextApp, args)
    }
}
