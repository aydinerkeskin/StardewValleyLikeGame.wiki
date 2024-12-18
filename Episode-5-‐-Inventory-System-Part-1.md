* "uipack_rpg_sheet" dosyasını "Assets -> Sprites" klasörü altına sürüklüyoruz. Inspector den "Sprite Mode: Multiple", "Filter Mode: Point(no filter)" ayarlarını yapıp "Apply" butonuna basıyoruz. "Sprite Editor" den invetory yapımında kullanmak üzere "WindowBase" ve "InventorySlot" görsellerini kesiyoruz.

* "GameObject -> UI -> Panel" ile inventoryPanel ini oluşturuyoruz. Oluşturduğumuz bu panel'i "Hierarchy" den seçip "Inspector" de "Source Image" alanına bir önceki adımda oluşturduğumuz "WindowBase" imajını atıyoruz. Seçtiğimiz imajın rengini tamamen gösterebilmek için "Color" alanın "A" değerini en sağa çekiyoruz. Paneli "Inspector" den "middle-center" olarak ayarladık "width:622" ve "height:300" olarak boyutlandırdık. 

* Paneli bu haliyle kontrol ettiğimizde gerdirilmiş uzatılmış pixel kenarları gördük. Bu kötü görüntüden kurtulmak için panel için kullandığımız görsellerin kenar sınırlarını görselin içine çekeceğiz. "Sprites -> uipack_rpg_sheet" görselini seçip "Inspector" den "Sprite Mode -> Mesh Type: Full Rect" olarak ayarladık ve "Apply" ile uyguladık. "Slice Editor" üzerinden daha önce parçaladığımız 2 görseli seçiyoruz, "Sprite" panelinden "Border" ın "L,T,R,B" değerini "8" olarak güncelleyip "Apply" ettik. Var olan güncellemeyi ekrana yansıtabilmek için inventoryPanel in "Source Image" alanına güncellenen görseli tekrardan atıyoruz.

* "Canvas -> InventoryPanel" üzerinde sağ tıkla açılan menüden "UI -> Button" nesnesi oluşturup "Inventory Button" ismini veriyoruz. İçerisindeki "Text" nesnesinin text değerini siliyoruz. "Inspector" den "width" ve "height" değerini 48 olarak güncelliyoruz. İlk adımda parçalayıp oluşturduğumuz "InventorySlot" isimli görseli butonun "Source Image" alanına atıyoruz. Bu butonu daha fazla kullanacağımız için "Assets -> Prefabs" içerisine sürüklüyoruz.

* Inventor Panel içerisinde bir sürü buton ekleyeceğiz tek tek sürüklemek zor olacağından "Grid Layout Group" üzerinden yerleşimini ayarlayacağız. Inspector den ekledik. Ayarları aşağıdaki gibi yapılandırıyoruz:
   * Padding
      * Left: 12
      * Right: 12
      * Top: 12
      * Bottom: 12
   * Cell Size
      * X: 48
      * Y: 48
   * Spacing
      * X: 2
      * Y: 2
   "InventoryPanel" içerisine 36 adet "InventoryButton" ekliyoruz, her satırda 12 olmak üzere 3 satır halinde butonlar yerleşiyor.

* Unity nin menülerine script ile müdehale etme şansımız var, scriptable obje oluşturmamız da yardımcı olacak bir script oluşturuyoruz.

```c#
[CreateAssetMenu(menuName = "Data/Item")]
public class Item : ScriptableObject
{
    public string Name;
    public bool Stackable;
    public Sprite Icon;
}
```

Script içerisindeki "Data/Item" ın etkisini şu şekilde test ediyoruz. "Project" panelinde sağ tuşla açılan menüde "Create" sekmesine geliyoruz. Sekme açıldığında en üstte "Data" isminde bir sekme daha ekleniyor, bu sekmenin de üzerinde geldiğimizde "Item" isminde bir sekmenin eklendiğini görüyoruz. "Item" sekmesinin seçilmesi durumunda proje paneli hangi klasörde açıksa "New Item(Item)" isminde bir obje oluşturuluyor. Oluşturulan bu objeyi seçip "Inspector" açıldığında aşağıdaki property lere sahip olduğunu görürüz:
   * Script: Item
   * Name: 
   * Stackable: 
   * Icon: None (Sprite)

* "Assets -> Sprites" klasörü altına "ItemSprites" klasörünü oluşturuyoruz. "I_Rock01", "W_Staff01" ve "W_Sword011" imajlarını bu yeni klasöre sürüklüyoruz. Sonrasında tüm bu imajları seçip "Inspector" den "Filter Mode: Point (no filter)" olarak güncelleyip "Apply" ile kaydediyoruz. "Assets" klasörü altına "Items" isminde bir klasör oluşturup içerisine yeni oluşturduğumuz "Sağ Tık -> Create -> Data -> Item" ile 3 adet nesne oluşturuyoruz.
   * Stone
      * Name: Stone
      * Stackable: true
      * Icon: I_Rock01
   * Sword
      * Name: Sword
      * Stackable: false
      * Icon: W_Sword011
   * Wood
      * Name: Wood
      * Stackable: false
      * Icon: W_Staff01
Oluşturduğumuz nesnelere yukarıdaki gibi imaj atamalarını yapıyoruz.

* "InventoryPanel" deki 36 alanı yönetmede kullanılacak menü yü aşağıdaki script ile oluşturuyoruz.

```c#
[Serializable]
public class ItemSlot
{
    public Item item;
    public int count;
}
[CreateAssetMenu(menuName = "Data/Item Container")]
public class ItemContainer : ScriptableObject
{
    public List<ItemSlot> slots;
}
```

"Assets -> Items" seçiliyken sağ tıklıyoruz, "Create -> Data -> Item Container" ile nesneyi oluşturup "Inventory" ismini veriyoruz. "Inventory" seçiliyken "Inspector" den "Slots -> Size: 36" ile 36 slotluk bir alan oluşturuyoruz.

* "InventoryButton" ile inventory slotu içerisinde hangi tip nesne olduğunu ve kaç adet olduğunu göstermek istiyoruz. "InventoryButton" objesini "Prefabs" ler içerisine aldığımızdan "Prefabs" içerisinde yapacağımız güncelleme "InventoryPanel" içerisinde sahnede bulunan tüm slotları etkileyeceğinden güncellemeyi prefabs üzerinde yapacağız. 
   * "Prefabs" içerisindeki "InventoryButton" u çift tıklayıp "Hierarcy" de bu prefab'e odaklanıyoruz. "ImageButton" üzerinde sağ tıklayıp açılan menüden "UI -> Image" ekliyoruz. "Hierarcy" de "Text" in üzerine sürüklüyoruz. "Inspector" den "middle-center" olarak konumlandırıp "Width:40" ve "Height:40" olarak ayarlıyoruz. "Text" in alt ve sağ kenarlarını butonun içerisine doğru konumlandırıyoruz. Varsayılan text değerini "9999" olarak güncelliyoruz. "Character -> Font Style: Bold", "Paragraph -> Aligment: Sağ alt" olarak güncelliyoruz.
   * "Assets -> Scripts" altına "InventoryButton" scriptini oluşturuyoruz. Oluşturduğumuz scripti "InventoryButton" prefab'ine ekliyoruz.

```c#
public class InventoryButton : MonoBehaviour
{
    [SerializeField] Image icon;
    [SerializeField] Text text;
    int myIndex;
    public void SetIndex(int index)
    {
        myIndex = index;
    }
    public void Set(ItemSlot slot)
    {
        icon.gameObject.SetActive(true);
        icon.sprite = slot.item.Icon;
        if (slot.item.Stackable == true)
        {
            text.gameObject.SetActive(true);
            text.text = slot.count.ToString();
        }
        else
        {
            text.gameObject.SetActive(false);
        }
    }
    public void Clean()
    {
        icon.sprite = null;
        icon.gameObject.SetActive(false);
        text.gameObject.SetActive(false);
    }
}
```

   * "InventoryButton" için oluşturduğumuz ve ilişkilendirdiğimiz script deki alanları prefab deki alanlarla bağlamamız gerekiyor. "InventoryButton" içerisindeki "Image" ve "Text" alanlarını "Inspector" deki "Inventory Button (Script)" içerisindeki "Icon" ve "Text" alanlarına sürükleyip bırakıyoruz.

* "InventoryPanel" için aşağıdaki gibi bir script oluşturuyoruz. "Inspector" den "Inventory Panel (Script)" altındaki "Inventory" alanına "Assets -> Items -> Inventory" objesini sürükleyip bırakıyoruz. "InventoryPanel" altında oluşturduğumuz tüm butonları seçip "Buttons" alanına sürüklüyoruz.

```c#
public class InventoryPanel : MonoBehaviour
{
    [SerializeField] ItemContainer inventory;
    [SerializeField] List<InventoryButton> buttons;

    private void Start()
    {
        SetIndex();
        Show();
    }

    private void SetIndex()
    {
        for (int i = 0; i < inventory.slots.Count; i++)
        {
            buttons[i].SetIndex(i);
        }
    }

    private void Show()
    {
        for (int i = 0; i < inventory.slots.Count; i++)
        {
            if (inventory.slots[i].item == null)
            {
                buttons[i].Clean();
            }
            else
            {
                buttons[i].Set(inventory.slots[i]);
            }
        }
    }
}
```

* Ana karakterimizin "I" butonuna bastığında "InventoryPanel" i açıp, "I" butonuna bastığımızda kapatmasını sağlayacak güncellemeyi yapacağız. "Hierarchy > Canvas > InventoryPanel" i seçip "Inspector" penceresinden en üstteki aktif mi check box'ını kaldırıyoruz ki uygulama açıldığında "InventoryPanel" görününür olmasın. "Project" panelinden "Assets > Scripts" klasörü altına "InventoryController" scriptini oluşturuyoruz. Oluşturduğumuz scripti "MainCharacter" üzerine sürükleyerek bağlıyoruz.

```c#
public class InventoryController : MonoBehaviour
{
    [SerializeField] GameObject panel;
    private void Update()
    {
        if (Input.GetKeyDown(KeyCode.I))
        {
            panel.SetActive(!panel.activeInHierarchy);
        }
    }
}
```

* Yere düşen nesneleri inventory slotlarına eklemeyi sağlayacak güncellemeleri yapacağız.
   * "ItemContainer" scripti içerisine eklemeyi sağlayacak "Add" metodunu ekliyoruz.

```c#
[CreateAssetMenu(menuName = "Data/Item Container")]
public class ItemContainer : ScriptableObject
{
    public List<ItemSlot> slots;
    public void Add(Item item, int count = 1)
    {
        if (item.Stackable == true)
        {
            ItemSlot itemSlot = slots.Find(x => x.item == item);
            if (itemSlot != null)
            {
                itemSlot.count += count;
            }
            else
            {
                itemSlot = slots.Find(x => x.item == null);
                if (itemSlot != null)
                {
                    itemSlot.item = item;
                    itemSlot.count = count;
                }
            }
        }
        else
        {
            //Add Non Stackable item to ours item container
            ItemSlot itemSlot = slots.Find(x => x.item == null);
            if (itemSlot != null)
            {
                itemSlot.item = item;
                itemSlot.count = count;
            }
        }
    }
}
```

   * Ana karakterimizle oyun içi tüm nesnelerin iletişimini sağlayan "GameManager" scriptine "ItemContainer" tipindeki "InventoryContainer" nesnesini ekliyoruz. "Hierarchy" panelinden "GameManager" nesnesini seçiyoruz, "Inspector" den "Game Manager (Script)" sekmesi altındaki "Inventory Container" alanına "Project" panelindeki "Assets > Items > Inventory" nesnesini seçip bağlıyoruz.

```c#
public class GameManager : MonoBehaviour
{
    .
    .
    .
    public ItemContainer inventoryContainer;
}
```

   * Ana karakterin yerden nesne aldığında tetiklenen "PickUpItem" scripti içerisine "GameManager" üzerinden "inventoryContainer" a nesne ekleyecek bloğu ekliyoruz.

```c#
public class PickUpItem : MonoBehaviour
{
   ...
   private void Update()
   {
        ...
        if (distance < 0.1f)
        {
            Debug.Log("pick up item.");

            if (GameManager.Instance.inventoryContainer != null)
            {
                GameManager.Instance.inventoryContainer.Add(item, count);
            }
            else
            {
                Debug.LogWarning("No inventory container attached to the game manager.");
            }

            // Yerden alınabilir obje 0.1f den yakınsa, tamamen sahneden kaldırılıyor.
            Destroy(gameObject);
        }
    }
}
```

   * Uygulamayı çalıştırdığımızda inventory ye eklenen odunları gösteremedik, "InventoryPanel" scriptine aşağıdaki güncellemeyi yapıyoruz.

```c#
public class InventoryPanel : MonoBehaviour
{
    ...
    private void OnEnable()
    {
        Show();
    }
    ...
}
```

* Uygulamayı çalıştırıp yerdeki odunları inventory ye eklediğimizi görüyoruz. Şimdi şöyle bir problemimiz var, oyunu kapatıp tekrar açtığımızda bir önceki oyundan inventory ye eklenen odunlar inventory de kalıyor. Bu aşamada unity nin "Inspector" ekranına bir buton ekleyip bu buton tıklandığında tüm slotları boşaltacak bir eklenti yazacağız. Bunun için "Assets" klasörü altına "Editor" isminde bir klasör oluşturuyoruz. Bu klasörün içerisine "ItemContainerEditor" isminde bir script oluşturuyoruz. Oluşturduğumuz bu script ile tüm "ItemContainer" dan türeyen nesneler etkilenmektedir. "Assets > Items" altındaki "Inventory" nesnesini seçip "Inspector" panelini açtığımızda "Clear container" butonun eklendiğini görürüz. Bu buton slot içerisinde atanmış tüm değerleri silmektedir.

```c#
[CustomEditor(typeof(ItemContainer))]
public class ItemContainerEditor : Editor
{
    public override void OnInspectorGUI()
    {
        ItemContainer container = target as ItemContainer;
        if (GUILayout.Button("Clear container"))
        {
            for (int i = 0; i < container.slots.Count; ++i)
            {
                container.slots[i].item = null;
                container.slots[i].count = 0;
            }
        }
        DrawDefaultInspector();
    }
}
```