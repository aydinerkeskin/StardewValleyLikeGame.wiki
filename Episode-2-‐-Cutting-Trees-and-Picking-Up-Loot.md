# Episode 2 - Cutting Trees and Picking Up Loot
 
  * Karakterin üzerinde hareket edeceği alanı oluşturacağız, bunun için paletimizi oluşturacağız. "Sprites" altındaki "**Overworld**" resmini seçiyoruz. Sonrasında "Inspector" üzerinde "**Sprite Mode: Multiple**" ve "**Pixel Per Unit: 16**" olarak güncelleyip, "Apply" butonuna basıyoruz. "Sprite" editörü açıp "**Slice -> Type: Grid By Cell Size**" seçiyoruz, "**Pixel Size X: 16 Y: 16**" olarak ayarlayıp "Apply" ile dilimliyoruz.

  * En üstteki ana panelden "**GameObject -> 2D Object -> Tilemap**" seçilerek yeni bir tilemap oluşturuyoruz. "Hierarchy" panelinde "Grid -> Tilemap" olarak projeye eklendi.

  * Eklediğimiz bu tuvali boyamak için bir palete ihtiyacımız var. En üst panelden "Window -> 2D -> Tile Palette" seçilerek palet ekranı açılır. Kullanımı kolaylaştırmak için "Project" ekranının yanına sürüklüyoruz.
    * "Tile Palette" ekranı açıkken sol taraftaki "Create New Palette" seçilerek "**Name: OverworldPalette**" ismi girilir ve "Create" butonuna basılır. Oluşturulacak paletin kaydedileceğini sormak için bir dialog açılacak. "Sprites" klasörünün altına "Palette" klasörü oluşturuldu.
    * "Tile Palette" ekranı açıkken, "Sprites" klasörü altındaki "Overworld" görselini paletin ortasına sürüklüyoruz. Dosya sürüklendiği anda paletin kaydedileceği dosya seçimi için bir dialog açılıyor. Açılan dialog da "Sprites -> Palette" klasörünün altına "OverworldPalette" klasörünü oluşturup seçiyoruz.
    * Palet şuan için kullanıma uygun, sahneyi boyamaya başlıyoruz. "Tile Palette" üzerindeki çimi ve fırçayı seçip, "Scene" sahneyi açıp boyuyoruz.

  * Kesilecek ağacı oluşturacağız. Ağaç görseli "objects" içerisinde, ağacı kesip çıkarmamız gerekiyor. "objects" seçiliyken, "Inspector" üzerinde "**Sprite Mode: Multiple**" ve "**Pixel Per Unit: 16**" olarak güncelleyip, "Apply" butonuna basıyoruz. "Sprites Editor" butonuyla editörü açıp sadece almak istediğimiz ağacı mouse ile seçip "Apply" butonuyla ağaç dilimini alıyoruz. "Sprites" altında "objects" görselinin alınta dilimlenmiş "objects_0" ağaç görselini sahneye sürükleyip bırakıyoruz.

  * Sahnedeki "objects_0" ağaç objesine çarpılabilir olması için "Box Collider 2D" ekliyoruz. Ağaç görselinin kenarlarında boşluklar var bu boşlukların çarpılabilir olmaması için collider'ın sınırlarını manuel olarak sahnede güncelliyoruz.

  *  Sahnedeki "MainCharacter" in çarpabilir olması için "Box Collider 2D" ekliyoruz. Karakterin dönmesinin önüne geçmek için "Rigidbody 2D" içerisindeki "**Contraints -> Freeze Rotation -> Z: Checked**"

  * Cinemachine ve Ana kamera sahnede karakterimizi görmemize engel oluyor. "Scene" sahne açıkken sağ üst köşede "Gizmos" menüsünden kameraların görünümünü engelliyoruz.

  * Oyun içerisinde 2 tür etkileşim olacak 1. si bir şeye yaklaşıp etkileşime geç butonuna tıkladığımızda 2. si araçları kullandığımızda. Araçlardan etkilenmeyi sağlayacak ve miras alıncak aşağıdaki sınıfı oluşturuyoruz.
```c#
public class ToolHit : MonoBehaviour
{
    public virtual void Hit()
    {
        
    }
}
```

  * Sahnedeki "object_0" ağaç nesnesinin üzerine "TreeCuttable" scriptini oluşturuyoruz. Ağaç üzerine araç kullanılması durumunda objenin silinmesini sağlayacak.
```c#
public class TreeCuttable : ToolHit
{
    public override void Hit()
    {
        Destroy(gameObject);
    }
}
```

  * Ağacın kesilme işlemine ara veriyoruz, ana karakterin hareket etmediğinde idle durumda kalmasını sağlayacak güncellemeler yapacağız. 
    * "Animator" penceresini açıyoruz ve 3 yeni parametre oluşturuyoruz. "lastHorizontal(float)", "lastVertical(float)", "isMoving(bool)"
    * "MainCharacter" üzerine tanımlı "CharacterController2D" scriptinde bu yeni parametrelerin eklenmesini sağlıyoruz, scriptin son hali aşağıdaki gibir:
```c#
[RequireComponent(typeof(Rigidbody2D))]
public class CharacterController2D : MonoBehaviour
{
    private Rigidbody2D _rigidbody2D;
    [SerializeField]
    public float speed = 2.0f;
    private Vector2 _motionVector;
    private Animator _animator;
    public Vector2 LastMotionVector;
    public bool IsMoving;
    void Awake()
    {
        _rigidbody2D = GetComponent<Rigidbody2D>();
        _animator = GetComponent<Animator>();
    }
    void Update()
    {
        float horizontal = Input.GetAxisRaw("Horizontal");
        float vertical = Input.GetAxisRaw("Vertical");
        _motionVector = new Vector2(horizontal, vertical);
        _animator.SetFloat("horizontal", horizontal);
        _animator.SetFloat("vertical", vertical);
        IsMoving = (horizontal != 0.0f || vertical != 0.0f);
        _animator.SetBool("isMoving", IsMoving);
        if (horizontal != 0.0f || vertical != 0.0f)
        {
            LastMotionVector = new Vector2(horizontal, vertical).normalized;
            _animator.SetFloat("lastHorizontal", horizontal);
            _animator.SetFloat("lastVertical", vertical);
        }
    }
    void FixedUpdate()
    {
        Move();
    }
    private void Move()
    {
        _rigidbody2D.velocity = _motionVector * speed;
    }
}
```

  * "Animator" penceresinde sağ tıklayıp "Create State -> From New Blend Tree" ile yeni bir blend tree oluşturuyoruz ismine de "Idle" ismini veriyoruz.
    * "Idle" animasyonunun üzerine sağ tıklayıp "Set as Layer Default State" ile ana animasyonun "Idle" olmasını sağlıyoruz.
    * "Idle" blend tree sini çift tıklıyoruz. Açılan pencereden blend tree yi seçiyoruz. "Blend Type: 2D Simple Directional" tipini seçiyoruz. Parametre olarak "lastHorizontal" ve "lastVertical" değerlerini seçiyoruz. Inspector den 4 adet motion ekliyoruz. Oluşturduğumuz bu 4 motion için animasyon kliplerini seçiyoruz.
      * MainCharacter_WalkAnimation_Right -> PosX: 1, PosY: 0
      * MainCharacter_WalkAnimation_Up -> PosX: 0, PosY: 1
      * MainCharacter_WalkAnimation_Left -> PosX: -1, PosY: 0
      * MainCharacter_WalkAnimation_Down -> PosX: 0, PosY: -1
    * "Movement" dan "Idle" a, "Idle" dan "Movement" a "MakeTransition" ile bağlantıyı kuruyoruz. "**Movement -> Idle**" arasındaki transition seçilip "**BlendTree Parameters -> Condition -> isMoving: false**" değeri atanıyor. "**Idle -> Movement**" arasındaki transition seçilip "**BlendTree Parameters -> Condition -> isMoving: true**" değeri atanıyor.

  * "MainCharacter" için "ToolsCharacterController" scriptini oluşturuyoruz. Oluşturacağımız bu script sayesinde mouse'un sol tuşuna tıkladığımızda karakterin etrafındaki çemberin içerisinde "ToolHit" tipinde bir nesne varsa, bu nesneye vuracağız.

```c#
public class ToolsCharacterController : MonoBehaviour
{
    private CharacterController2D _character;
    private Rigidbody2D _rigidbody2D;
    [SerializeField]
    float offsetDistance = 1.0f;
    [SerializeField]
    float sizeOfInteractableArea = 1.2f;
    private void Awake()
    {
        _character = GetComponent<CharacterController2D>();
        _rigidbody2D = GetComponent<Rigidbody2D>();
    }
    private void Update()
    {
        if (Input.GetMouseButtonDown(0))
        {
            UseTool();
        }
    }
    private void UseTool()
    {
        Vector2 position = _rigidbody2D.position + _character.LastMotionVector * offsetDistance;
        Collider2D[] colliders = Physics2D.OverlapCircleAll(position, sizeOfInteractableArea);
        foreach (var collider2D in colliders)
        {
            ToolHit hit = collider2D.GetComponent<ToolHit>();
            if (hit != null)
            {
                Debug.Log("Ovv someting Hitto!!!");
                hit.Hit();
                break;
            }
        }
    }
}
```

  * Ağacı kestiğimizde yere rastgele kütüklerin düşmesini istiyoruz. 
    * "Sprites" klasörü altındaki "Overworld" dosyasını seçiyoruz. "Inspector" den "Sprite Editor" butonu ile dilimleyiciyi açıp kütüğü seçip dilimliyoruz.
    * "TreeLog" görselini sahneye alıp boyutunu küçültüyoruz. Eklediğimiz bu "TreeLog" objesi yerden alınabilir bir obje olmalı, bunun için "PickUpItem" isminde bir script oluşturuyoruz. Bu aşamada yere düşen objenin ana karakterle arasındaki mesafenin hesaplanmasına ihtiyacımız var bu nedenle "GameManager" sınıfını oluşturuyoruz. Bu sınıf singleton olarak çalışıyor.
    * "Hierarchy" ekranından sağ tıkla açılan menüden "**GameManager**" isminde boş bir obje oluşturuyoruz. 
    * "GameManager" objesine biraz önce oluşturduğumuz "GameManager" scriptini ekliyoruz. "Inspector" panelinde "GameManager" scriptinden dolayı eklenen paneldeki "Player" alanına "Hierarchy" ekranındaki "MainCharacter" objesini sürükleyip ekliyoruz.
### GameManager
```c#
public class GameManager : MonoBehaviour
{
    public static GameManager Instance;

    private void Awake()
    {
        Instance = this;
    }

    public GameObject Player;
}
```

### PickUpItem
```c#
public class PickUpItem : MonoBehaviour
{
    private Transform _player;
    [SerializeField] float speed = 3.5f;
    [SerializeField] float pickUpDistance = 1.5f;
    [SerializeField] float ttl = 10.0f; // Yere düşen obje 10 sn de yerinden kaldırılmazsa, silinecek.
    private void Awake()
    {
        _player = GameManager.Instance.Player.transform;
    }
    private void Update()
    {
        ttl = ttl - Time.deltaTime;
        if (ttl < 0)
        {
            Debug.Log("ttl expired!!!");
            Destroy(gameObject);
        }
        // Yerdeki alınabilir objeyle, oyuncunun arasındaki mesafe tespit ediliyor.
        float distance = Vector3.Distance(transform.position, _player.position);
        if (distance > pickUpDistance)
        {
            // Yerden alınabilir ojeye yakın değilsek, oyuncunun yanına çekmeyeceğiz.
            return;
        }
        // Yerden alınabilir ojeye yakın, oyuncunun yanına çekeceğiz.
        transform.position = Vector3.MoveTowards(transform.position, _player.position, speed * Time.deltaTime);
        if (distance < 0.1f)
        {
            Debug.Log("pick up item.");
            // Yerden alınabilir obje 0.1f den yakınsa, tamamen sahneden kaldırılıyor.
            Destroy(gameObject);
        }
    }
}
```
    * "objects_0" isimli ağaç objesine atadığımız "TreeCuttable" scriptine ana karakterin vuruşu sonrası 5 adet ağaç parçası düşürüp, ağacı sahneden kaldıracak güncellemeyi yapacağız.

### TreeCuttable
```c#
public class TreeCuttable : ToolHit
{
    [SerializeField] GameObject pickUpDrop;
    [SerializeField] int dropCount = 5;
    [SerializeField] float spread = 0.7f;
    public override void Hit()
    {
        // Ağaç kesildiğinde "dropCount" kadar kütük oluşturacağız.
        while (dropCount > 0)
        {
            dropCount -= 1;
            // Her bir kütüğün düşeceği kordinatı belirliyoruz.
            // Ağacın o anki kordinatını aldık.
            Vector3 position = transform.position;
            // "spread" + rastgele bir değer üretip, rastgele [X,Y] kordinatları belirledik.
            position.x += spread * UnityEngine.Random.value - spread / 2;
            position.y += spread * UnityEngine.Random.value - spread / 2;
            GameObject go = Instantiate(pickUpDrop);
            go.transform.position = position;
        }
        Destroy(gameObject);
    }
}
```