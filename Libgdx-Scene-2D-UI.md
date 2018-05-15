# Create Listview
``` java
public class ScreenWithList extends MenuScreen {


    private List<String> previewList;

    @Override
    public void buildStage() {
        super.buildStage();
        // Creates a new table with the defaultSkin
        final Table root = new Table(assetManager.defaultSkin);
        // Set background
        root.setBackground(new NinePatchDrawable(assetManager.defaultSkin.getPatch("default-window")));
        root.setFillParent(true);
        previewList = new List<>(assetManager.defaultSkin);
        // List needs to be inside a scrollPane to be scrollAble
        ScrollPane scrollPane = new ScrollPane(previewList);
        root.add(scrollPane).height(Gdx.graphics.getHeight()/2f);

        Array<String> array = new Array<>();
        array.add("Not set");
        // First item in the list view needs to be set with list.setItems(Array<T> array);
        previewList.setItems(array);
        for (int i = 0; i < 30; i++) {
            // To add more items to the list
            previewList.getItems().add("10.0.0."+i);
        }
        // To remove an item from the list
        previewList.getItems().removeIndex(0);

        // To check if an item has been selected
        previewList.addListener(new ChangeListener() {
            @Override
            public void changed(ChangeEvent event, Actor actor) {
                System.out.println(previewList.getSelected());
            }
        });
        // adds table to stage
        addActor(root);
    }
}
```