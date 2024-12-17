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