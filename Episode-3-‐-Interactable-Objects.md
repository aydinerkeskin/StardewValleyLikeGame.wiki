* Ana karaktere uyguladığımız animasyon sadece 4 yöne dönüp yürümeyi sağlıyor. Yürümeye ek olarak alet kullanımını da ekleyebilmek için yeni bir sprite sheet dilimlemesi yapacağız. "Sprites" klasörü altına daha önce eklediğimiz "spriteshadowless" görselini seçiyoruz. "Sprite Mode: Multiple", "Pixel Per Unit: 32" ve "Filter Mode: Point(no filter)" seçip "Apply" butonuna basıyoruz. Sonrasında "Sprite Editor" butonuna basarak dilimleme ekranını açıyoruz. "Slice -> Type: Grid By Cell Size, Pixel Size X:30 Y:45" olarak seçip dilimliyoruz.

* Dilimlediğimiz bu sprite lar üzerinden yeni animasyonlar oluşturacağız. "Sprites -> AnimationClips" klasörünün altına yeni animasyonları kaydetmek için "CharacterAnimations" isminde bir klasör oluşturuyoruz. Sprite sheet yapısı gereği her hareketi 3 er karede yapıyor, bu yüzden kareleri üçer üçer seçip sahneye sürüklememiz lazım. Her bir sürükleme sonrasında "Sprites -> AnimationClips -> CharacterAnimations" klasörünü seçip bir isim vermemiz gerekiyor. Tüm isimlendirmeler şu şekilde olacak.
  * MainCharacter_WalkAnimation_Up.anim
  * MainCharacter_ActAnimation_Up.anim
  * MainCharacter_WalkAnimation_Down.anim
  * MainCharacter_ActAnimation_Down.anim
  * MainCharacter_WalkAnimation_Left.anim
  * MainCharacter_ActAnimation_Left.anim
  * MainCharacter_WalkAnimation_Right.anim
  * MainCharacter_ActAnimation_Right.anim
"Sprites -> AnimationClips -> CharacterAnimations" klasörü altında oluşmuş olan tüm controller'ları siliyoruz. Sahnede bulunan "spriteshadowless_0..21" isimli tüm objeleri siliyoruz.

* "Animator" penceresinden "Idle" ve "Movement" içerisindeki animasyonları yeni oluşturduklarımızla güncelliyoruz. Animasyon içerisindeki karelerin sayısı az olduğundan çok hızlı gösteriliyor hızını azaltmamız gerekiyor. "Sprites -> AnimationClips -> CharacterAnimations" içerisindeki animasyonları seçip "Animation" penceresini açıyoruz. "Animation" penceresinin sağ üst köşesindeki üç noktayı tıklıyoruz, açılan menüden "Show Sample Rate" ile animasyondaki örnek oranını yürüme animasyonları için 4, hareket animasyonları için 6 olarak düzenliyoruz.

* "MainCharacter" için "Character" isminde bir script oluşturuyoruz. Etkileşimde bulunulabilir objelerle olan bağlantıda bu sınıf kullanılacak.

```#c
public class Character : MonoBehaviour
{
    // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        
    }
}
```

* Sandıkla etkileşimi oluşturacağız. "Sprites" klasörü altındaki "chest2" isimli görseli seçiyoruz. "Sprite Mode: Multiple", "Pixel Per Unit: 32" ve "Filter Mode: Point(no filter)" seçip "Apply" butonuna basıyoruz. Sonrasında "Sprite Editor" butonuna basarak dilimleme ekranını açıyoruz. Görselin içerisinde 2 adet sandık görseli var ikisini ayrı ayrı seçip "chest_closed" ve "chest_opened" isimlerini vererek dilimliyoruz.

* Sandık için "Hierarchy" panelinde empty bir obje oluşturup "ChestObject" ismini veriyoruz. Önceki adımda dilimlediğimiz 2 görseli bu obje içerisine sürüklüyoruz. "ChestObject" objesine "Box Collider 2D" ekliyoruz.

* Karakter diğer objelerle 2 tür etkileşim oluşturabiliyor. 1. si olan "ToolHit" in geliştirmesini yapmıştık, bunun 2. si olan "Interact" ın geliştirmesini yapacağız. Sandık gibi etkileşimde bulunulabilir objeler için bu sınıfın miras alınmasını sağlayacağız.

```#c
public class Interactable : MonoBehaviour
{
    public virtual void Interact(Character character)
    { 
    }
}
```

* "ChestObject" üzerine "LootContainerInteract" scriptini oluşturuyoruz. Bu script içerisinde kapalı ve açık sandık objelerini parametre olarak bekliyoruz. Kapan ve açılmayı "isOpen" belirleyecek. "Hierarchy" paneli açıkken "ChestObject" nesnesini seçiyoruz. "Inspector" de "LootContainerInteract" bloğu içerisindeki "Chest Closed" ve "Chest Opened" için "ChestObjest" altındaki "chest_opened" ve "chest_closed" görsellerini sürükleyip bırakıyoruz.

```#c
public class LootContainerInteract : Interactable
{
    [SerializeField] GameObject ChestClosed;
    [SerializeField] GameObject ChestOpened;
    [SerializeField] bool isOpened;
    public override void Interact(Character character)
    {
        if (isOpened == false)
        {
            isOpened = true;
            ChestClosed.SetActive(false);
            ChestOpened.SetActive(true);
        }
    }
}
```

* Ana karakterimizin sandıkla etkileşimini kurmak için "CharacterInteractController" scriptini oluşturuyoruz. Mouse'un 2. tuşu tıklandığına etrafta yeterli mesafe varsa "Interact" çağrımını yapılacaktır.
```#c
public class CharacterInteractController : MonoBehaviour
{
    CharacterController2D characterController;
    private Rigidbody2D _rigidbody2D;
    [SerializeField] float offsetDistance = 1.0f;
    [SerializeField] float sizeOfInteractableArea = 1.2f;
    Character character;
    private void Awake()
    {
        characterController = GetComponent<CharacterController2D>();
        _rigidbody2D = GetComponent<Rigidbody2D>();
        character = GetComponent<Character>();
    }
    private void Update()
    {
        if (Input.GetMouseButtonDown(1))
        {
            UseInteract();
        }
    }
    private void UseInteract()
    {
        Vector2 position = _rigidbody2D.position + characterController.LastMotionVector * offsetDistance;
        Collider2D[] colliders = Physics2D.OverlapCircleAll(position, sizeOfInteractableArea);
        foreach (var collider2D in colliders)
        {
            Interactable interactable = collider2D.GetComponent<Interactable>();
            if (interactable != null)
            {
                Debug.Log("Ovv someting Interacto!!!");
                interactable.Interact(character);
                break;
            }
        }
    }
}
```

16:38