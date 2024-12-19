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