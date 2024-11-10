* Gece gündüz döngüsünü "Universal Render Pipeline" üzerinden yapacağız. 
  * "Window -> Package Manager -> Unity Registry" içerisinden "Universal RP" paketini indiriyoruz. 
  * "Project" paneli içerisinde "Assets" klasörü altına "Pipeline" klasörü oluşturup, bu klasöre sağ tıkladığımız da açılan menüden "Create -> Rendering -> Universal Render Pipeline -> Pipeline Asset (Forward Renderer)" seçip kurulumu yapıyoruz. Bu oluşturma işleminden sonra "Pipeline" klasörünün altında "**UniversalRenderPipelineAsset**" ve "**UniversalRenderPipelineAsset_Renderer**" isminde 2 dosya oluşuyor.
  * "Project" paneli içerisinde "Assets -> Pipeline" klasörüne sağ tıkladığımız da açılan menüden "Create -> Rendering -> Universal Render Pipeline -> 2D Renderer (Experimental)" seçip kurulumu yapıyoruz. Oluşan dosyaya "**2DRendererData**" ismini verdim.
  * "Assets -> Pipeline" içerisinde oluşturmuş olduğumuz "UniversalRenderPipelineAsset" dosyasını seçiyoruz, "Inspector" da "General" dropdown menüsünü açıyoruz, "RendererList" içerisindeki 0. slota "Assets -> Pipeline" içerisindeki "2DRendererData" dosyasını seçiyoruz.
  * En üstteki menüden "Edit -> Project Settings" ayarını açıyoruz. Soldaki "Graphics" menüsünü seçiyoruz. "Scriptable Render Pipepline Settings" alanına listeden "UniversalRenderPipelineAsset" dosyasını seçiyoruz.
  * Proje ayarını yaptıktan sonra render için projeyi yükseltmemiz gerekiyor. En üstteki menüden "Edit -> Render Pipeline -> Universal Render Pipeline -> 2D Renderer -> Upgrade Project to 2D Renderer" seçip yükseltiyoruz. Sonrasında tüm sahneyi yükseltmemiz gerekiyor, en üstteki menüden "Edit -> Render Pipeline -> Universal Render Pipeline -> 2D Renderer -> Upgrade Scene to 2D Renderer" seçip yükseltiyoruz.
  * Sahne şuan da kapkaranlık, kontrol edilebilir bir ışık objesi oluşturacağız. En üstteki menüden "GameObject -> Light -> 2D -> Global Light" seçerek sahneye "Global Light 2D" isminde bir ışık kaynağı ekledik.

* "Hierarcy" panelindeki "GameManager" objesine gün döngüsünü yönetmek için "DayTimeController" scripti ekliyoruz. "Inspector" içerisinde "Night Time Curve" değerini "0-4 arası: 1, 6-21 arası: 0, 22-24 arası: 1"  olacak şekilde ayarlıyoruz.

```c#
public class DayTimeController : MonoBehaviour
{
    const float secondsInDay = 86400.0f;
    float time;

    [SerializeField] Color nightLightColor;
    [SerializeField] Color dayLightColor = Color.white;
    [SerializeField] AnimationCurve nightTimeCurve;
    [SerializeField] Text text;

    private void Update()
    {
        time += Time.deltaTime;
        text.text = time.ToString();
    }
}
```

* "Hierarcy" panelinde sağ tıkla açılan menüden "UI -> Text" ile bir text oluşturuyoruz. Sahneye "Canvas -> Text" objesi eklendi.

* "Hierarcy" panelindeki "GameManager" objesini seçip, "Inspector" dan "DayTimeController -> Text" değerine sahnedeki "Text" objesini atıyoruz.

* "DayTimeController" içerisinde animation curve ve ışık kaynağının bağlantısını sağlıyoruz.

```c#
public class DayTimeController : MonoBehaviour
{
    const float secondsInDay = 86400.0f;
    float time;

    [SerializeField] Color nightLightColor;
    [SerializeField] Color dayLightColor = Color.white;
    [SerializeField] AnimationCurve nightTimeCurve;
    [SerializeField] Text text;
    
    [SerializeField] float timeScale = 60f;
    float Hours
    {
        get { return time / 3600f; }
    }
    float Minutes
    {
        get { return time % 3600f / 60f; }
    }
    [SerializeField] Light2D globalLight;
    private int days;

    private void Update()
    {
        time += Time.deltaTime * timeScale;
        int hh = (int)Hours;
        int mm = (int)Minutes;
        text.text = hh.ToString("00") + ":" + mm.ToString("00");

        float v = nightTimeCurve.Evaluate(Hours);
        Color c = Color.Lerp(dayLightColor, nightLightColor, v);
        globalLight.color = c;

        if (time > secondsInDay)
        {
            NextDay();
        }
    }
    private void NextDay()
    {
        time = 0;
        days += 1;
    }
}
```