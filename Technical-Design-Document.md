Firebase IncrementalGame

<a name="contentver"/>
<h1>Content Version History </h1>



| Time  | Ver | Author | Change |
| ------------- | ------------- | ------------- | ------------- |
| 06/10/2021    | 0.0  |  yuukitakumi  | Initial Document |
| 06/10/2021  | 0.1  | yuukitakumi | Penambahan isi dokumen |

# Table of contents
* [Content Version History](#contentver)
* [Introduction](#intro)
* [Technical Overview](#to)
* [Technical Feature](#tf)
* [Technical Design](#td)
* [Administrative Data](#ad)
* [Reusable Codes](#rc)
* [Other Notes](#on)
       
<a name="intro"/>
<h1>1. Introduction </h1>

Firebase IncrementalGame adalah idle-clicker game dimana pemain mengumpulkan koin dengan cara meng-klik/tap ataupun dengan meninggalkannya. Player juga dapat menambah koin yang didapat setiap klik/tap dan per detik dengan meng-upgrade resource yang ada. Game ini mengimplementasikan firebase jadi pemain dapat menyimpan progress permainan secara cloud/online.

<h2> 1.1. Purpose & Objective  </h2>

Firebase IncrementalGame ditujukkan untuk para pemain game casual untuk mengisi waktu luang. dengan objective mengumpulkan koin sebanyak mungkin untuk selanjutnya mengupgrade resource ke level yang lebih tinggi.


<h2> 1.2. Project Scope   </h2>

Pada game ini akan diimplementasikan fitur-fitur berikut:
* Auto Collect
* Upgrade Level
* Unlock Resource
* Achievement
* Load From Local
* Load From Cloud (Firebase)

<a name="to"/>
<h1> 2. Technical Overview  </h1>


<h2> 2.1 Target System Requirements  </h2>

**Platform/OS:** Android 4.1 API level 16 <br>
**RAM:** 512MB

<h2> 2.2 Tools Used  </h2>

| User  | Tool | Use |
| ------------- | ------------- | ------------- |
| Prog    | Unity  |  Ver 2018.3.18f1  |
| Prog  | Java SDK  | jdk_v1.8.0 and jre_v1.8.0 |
| Prog  | Firebase Unity SDK  | FirebaseAnalytics.unitypackage and FirebaseStorage.unitypackage |

<h2> 2.3. Engines & Middleware  </h2>

Game ini akan dibuat menggunakan Unity2D game engine.

<h2> 2.4. File Format   </h2>

|    |   |   |
|--------|-------|--------------|
| Assets | .png | image used in game |
| Code script | .cs | game script |

<h2> 2.5. Technical Code  </h2>
<h3> 2.5.1. Technical Specification   </h3>

|    |   |
|--------|-------|
| platform | Android Mobile | 
| Programming Language | C# |


<a name="tf"/>
<h1> 3. Technical Feature  </h1>

<h2> 3.1 Auto Increase Coin  </h2>

Pada game ini pemain dapat memperoleh koin secara otomatis.

<h3> 3.1.1 Implementation 1 </h3>

Pada game object game manager diberikan script gamemanager yang isinya Auto Collect Percentage.

<h3> 3.1.2 Implementation 2 </h3>

Di canvas diberikan text indikasi berapa koin yang pemain dapat secara auto

<h3> 3.1.3 Selected Implementation </h3>

Script C# digunakan untuk mendapatkan auto collectnya dan game object canvas-text digunakan untuk menampilkan info koin auto.

<h2> 3.2 Tap Collect Coin  </h2>

Pemain dapat memperoleh koin dengan cara men-tap/klik layar.

<h3> 3.2.1 Implementation 1 </h3>

Membuat game object tap area untuk menandai area yang dapat di tap/klik oleh pemain

<h3> 3.2.2 Selected Implementation </h3>

Tap area mencakup area luar koin juga, supaya pemain tidak harus hanya men-tap/klik gambar koin.

<h2> 3.3 Unlock Resource  </h2>

Pemain dapat mengupgrade resource yang ada didalam game dengan fitur ini, dimana akan menambah jumlah koin yang diterima saat auto collect dan tap collect

<h3> 3.3.1 Implementation 1 </h3>

Resource unlock dibuatkan game object saat resource pemain mencukupi untuk meng-unlock resource selanjutnya.

<h3> 3.3.2 Selected Implementation </h3>

Game object image digunakan untuk memunculkan gambar unlock resource yang dimunculkan ke-scene.

<a name="td"/>
<h1> 4. Technical Design  </h1>

<h2> 4.1. Class Diagram </h2>

![Class Diagram Image](https://github.com/yuukitakumi/SI-FirebaseIncrementalGame/blob/main/class.png)

<h2> 4.2. Activity Diagram </h2>

![Activity Diagram Image](https://github.com/yuukitakumi/SI-FirebaseIncrementalGame/blob/main/active.png)

<a name="ad"/>
<h1> 5. Administrative Data  </h1>

Menggunakan firebase service

<a name="rc"/>
<h1> 6. Reusable Codes  </h1>

Reusable Codes bila ada

<a name="on"/>
<h1> 7. Other Notes  </h1>

Other Notes Bila ada