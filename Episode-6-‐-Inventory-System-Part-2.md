Bu bölüme başlarken proje dosyalarının klasörlerini yapılandırma ile başlıyoruz.
   * "Assets > Items" klasörünü "Assets > GameData" olarak güncelledik. "Assets > GameData > Items" isminde bir klasör oluşturduk. "Stone", "Wood" ve "Sword" nesnelerini "Items" klasörüne taşıdık.
   * "Prefabs" altına "GUI" isminde bir klasör oluşturduk. "ImageButton" prefab'ini bu klasöre taşıdık.
   * "Scripts" klasörü altına "Data" ve "GUI" isminde iki klasör oluşturduk. Oluşturduğumuz bu klasörlere aşağıdaki scriptleri sürükledik.
      * Data
         * Item
         * ItemContainer
      * GUI
         * InventoryButton
         * InventoryPanel
   * "Sprites" klasörü altına "GUI" isminde bir klasör oluşturup, "uipack_rpg_sheet" görselini buraya sürüklüyoruz.

***

Inventory içerisindeki slotların sürükle bırakla verileri aktarmasını sağlayacağız.
* "ItemDragAndDropController" isminde bir script oluşturup sahnedeki ana karakterin tüm etkileşimini sağlayan "GameManager" objesine atamasını sağlıyoruz.

```c#
public class ItemDragAndDropController : MonoBehaviour
{
    [SerializeField] ItemSlot itemSlot;
    private void Start()
    {
        itemSlot = new ItemSlot();
    }
    public void OnClick(ItemSlot newItemSlot)
    {
        if (itemSlot.item == null)
        {
            itemSlot.Copy(newItemSlot);
            newItemSlot.Clear();
        }
        else
        {
            Item item = newItemSlot.item;
            int count = newItemSlot.count;
            newItemSlot.Copy(itemSlot);
            itemSlot.Set(item, count);
        }
    }
}
```

* "ItemSlot" üzerinden işlemleri gerçekleştireceğimizden "ItemSlot" scriptine "Copy" ve "Clear" metodlarını ekliyoruz.

```c#
[Serializable]
public class ItemSlot
{
    public Item item;
    public int count;
    public void Copy(ItemSlot slot)
    {
        item = slot.item;
        count = slot.count;
    }
    public void Clear()
    {
        item = null;
        count = 0;
    }
    public void Set(Item item, int count)
    {
        this.item = item;
        this.count = count;
    }
}
```

* "GameManager" üzerindeki "DragAndDropController" scriptine erişimi sağlamak için instance'ına erişim için objeyi oluşturuyoruz.

```c#
public class GameManager : MonoBehaviour
{
    ...
    public ItemDragAndDropController dragAndDropController;
}
```

* InventoryPanel i üzerindeki butonlara tıklandıktan sonra yeni bir butona tıklanırsa slot içerisindeki veriyi değiştirecek güncellemeyi yapacağız. Güncelleme "InventoryButton" scripti üzerinde yapılacak, "IPointerClickHandler" interface ini uygulayacağız.

```c#
public class InventoryButton : MonoBehaviour, IPointerClickHandler
{
    ...
    public void OnPointerClick(PointerEventData eventData)
    {
        ItemContainer inventory = GameManager.Instance.inventoryContainer;
        GameManager.Instance.dragAndDropController.OnClick(inventory.slots[myIndex]);
        transform.parent.GetComponent<InventoryPanel>().Show();
    }
}
```

* Sürükleme efektini oluşturacağız. "Hierarchy" panelinde "InventoryPanel" in içerisinde bulunduğu "Canvas" objesine "Create > UI > Image" tipinde bir nesne ekliyoruz, ismini "DragItemIcon" olarak güncelliyoruz. "DragItemTcon" seçiliyken "Inspector" panelinden imajı pasif hale getiriyoruz, imajın boyutunu "Width:32" "Height:32" olarak güncelliyoruz, "Image" sekmesindeki "Raycast Target" checkbox ını kaldırıyoruz. İlk seçilen slotun içerisindeki kaynağın imajını "DragItemIcon" imajına atamak için "ItemDragAndDropController" scriptinde aşağıdaki güncellemeleri yapıyoruz.

```c#
public class ItemDragAndDropController : MonoBehaviour
{
    ...
    [SerializeField] GameObject itemIcon;
    RectTransform iconTransform;
    Image itemIconImage;

    private void Start()
    {
        ...
        iconTransform = itemIcon.GetComponent<RectTransform>();
        itemIconImage = itemIcon.GetComponent<Image>();
    }
    private void Update()
    {
        if (itemIcon.activeInHierarchy == true)
        {
            iconTransform.position = Input.mousePosition;
        }
    }
    public void OnClick(ItemSlot newItemSlot)
    {
        ...
        UpdateIcon();
    }

    private void UpdateIcon()
    {
        if (itemSlot.item == null)
        {
            itemIcon.SetActive(false);
            itemIconImage.sprite = null;
        }
        else
        {
            itemIcon.SetActive(true);
            itemIconImage.sprite = itemSlot.item.Icon;
        }
    }
}
```

"ItemDragAndDropController" tarafında güncellemeyi yaptık, şimdi yeni oluşturduğumuz "DragItemIcon" imajıyla bağlantıyı sağlayacağız. "ItemDragAndDropController" scripti "GameManager" objesine atandığı için bu objeyi seçip "Inspector" panelini açıyoruz. "Item Drag And Drop Controller (Script)" sekmesinde yeni oluşmuş olan "Item Icon" alanına "Hierarchy" panelinde "Canvas" altındaki "DragItemIcon" imajını sürükleyip birleştiriyoruz.

***

Inventory deki nesnelerin oyun dünyasına atılma kısmını yapmaya çalışacağız. 

* İlk olarak inventory den çıkardığımız nesnelerin tekrar oyun alanında oluşturulmasını sağlayacak "ItemSpawnManager" scriptini oluşturuyoruz. Sonrasında bu scriptin çalışabilmesi için sahnedeki "GameManager" objesine bağlıyoruz.

```c#
public class ItemSpawnManager : MonoBehaviour
{
    public static ItemSpawnManager Instance;

    private void Awake()
    {
        Instance = this;
    }

    [SerializeField] GameObject pickupItemPrefab;

    public void SpawnItem(Vector3 position, Item item, int count)
    {
        GameObject o = Instantiate(pickupItemPrefab, position, Quaternion.identity);
        o.transform.localScale = new Vector3(1, 1, 1);
        o.GetComponent<PickUpItem>().Set(item, count);
    }
}
```

* Ağaçların kesilmesi durumunda yere spawn etmek için kullandığımız "Assets > Prefabs > TreeLog" prefab'inin ismini "PickUpItemPrefab" olarak güncelliyoruz. Bu prefab in bağlı olduğu "PickUpItem" scripti üzerinde inventory slotundaki imaj ve adedi ile nesne oluşturulmasında kullanılacak scripti güncelliyoruz.

```c#
public class PickUpItem : MonoBehaviour
{
    ...
    public void Set(Item item, int count)
    {
        this.item = item;
        this.count = count;

        SpriteRenderer spriteRenderer = GetComponent<SpriteRenderer>();
        spriteRenderer.sprite = item.Icon;
    }
}
```

* InventoryPanel inin dışına mouse un sol tuşuyla tıklanması durumunda "ItemSpawnManager" üzerinden nesne oluşturma fonksiyonunu ekliyoruz.

```c#
public class ItemDragAndDropController : MonoBehaviour
{
    ...
    private void Update()
    {
        if (itemIcon.activeInHierarchy == true)
        {
            iconTransform.position = Input.mousePosition;

            if (Input.GetMouseButtonDown(0))
            {
                if (EventSystem.current.IsPointerOverGameObject() == false)
                {
                    Vector3 worldPosition = Camera.main.ScreenToWorldPoint(Input.mousePosition);
                    worldPosition.z = 0;
                    ItemSpawnManager.Instance.SpawnItem(worldPosition, itemSlot.item, itemSlot.count);

                    itemSlot.Clear();
                    itemIcon.SetActive(false);
                }
            }
        }
    }
    ...
}
```

* Ağaç kesildiğinde ortaya çıkan odunları bu yeni yönteme bağlıyoruz. "TreeCuttable" scriptinde aşağıdaki güncellemeleri yapıyoruz.

```c#
public class TreeCuttable : ToolHit
{
    ...
    [SerializeField] Item item;
    [SerializeField] int itemCountInOneDrop = 1;
    public override void Hit()
    {
        while (dropCount > 0)
        {
            ...
            ItemSpawnManager.Instance.SpawnItem(position, item, itemCountInOneDrop);
        }
        ...
    }
}
```

* "Assets > Prefabs" altındaki "Tree" nesnesini seçiyoruz "Inspector" panelinden "Tree Cuttable (Script)" sekmesini açıyoruz. "Item" alanına "Assets > GameData > Items" altındaki "Wood" nesnesni sürükleyip bağlıyoruz. "Item Count In One Drop" değerini 1 olarak giriyoruz.