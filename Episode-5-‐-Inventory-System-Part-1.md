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