# Hướng dẫn dành cho tân thủ - Tạo file .zipmod cho mô hình 3D dùng trong Studio HS2
_độ dễ: cực dễ_

**Tóm tắt nội dung**
- Hướng dẫn cơ bản về xuất file 3D
- Tạo prefab bằng Unity Engine
- Chuyển đổi Prefab thành file .zipmod cho **Studio Item** bằng Modding Tool của Hooh
  
 _Nếu bạn đã có thể thực hiện được tất cả những nội dung trên thì không cần đọc tiếp nữa._

_trao đổi thêm tại Discord:_ https://discord.gg/gxVcaj8QCD
## Yêu cầu:
### Kĩ năng tối thiểu:
- Biết dùng PC
- Đọc hiểu tiếng Việt, If you don't use Vietnamese, you don't need to read anymore, there is a better guide for you [here](https://hooh-hooah.github.io/#/)
### Phần cứng:
- PC hoặc thiết bị tương tự có thể sử dụng chạy được [Honey Select 2](https://store.steampowered.com/app/1631080/HoneySelect2Libido_DX/), _không đáp ứng được cái này thì đồng chí không cần đọc nữa đâu_
- Bàn phím và chuột. _Đừng dùng touch pad hay tay cầm, đừng tăng độ khó theo cách đó._
### Phần mềm:
- Studio của Honey Select 2 hoặc AI-Shoujo ( nếu bạn thích xài đồ chùa thì tải về từ [BetterRepack](https://dl.betterrepack.com/public/#list-honeyselect2dx) còn nếu bạn là một vị game thủ có đạo đức, hãy mua game trên Steam rồi tải HF patch trên BetterRepack sau) Bắt buộc phải dùng Mod-pack hoặc Patch của BetterRepack
- Phần mềm dựng mô hình 3D ([Blender](https://www.blender.org/), [Maya](https://www.autodesk.com/asean/products/maya/overview?term=1-YEAR&tab=subscription&mktvar002=afc_asean_nmpi_ppc&AID=13425272&PID=8206971&gclsrc=aw.ds&&cjevent=CjwKCAiAlKrYBhBuEiwA4o3xo4RU1_dRcgNf99IOCrj1ZzBnqkcnKq_AtgBJioUZTpSBbUzckJH6kxoCarAQAvD_BwE&click_id=CjwKCAiAlKrYBhBuEiwA4o3xo4RU1_dRcgNf99IOCrj1ZzBnqkcnKq_AtgBJioUZTpSBbUzckJH6kxoCarAQAvD_BwE&gclid=CjwKCAiAlKrYBhBuEiwA4o3xo4RU1_dRcgNf99IOCrj1ZzBnqkcnKq_AtgBJioUZTpSBbUzckJH6kxoCarAQAvD_BwE&gclsrc=aw.ds&gad_source=1&gad_campaignid=21039297752&gbraid=0AAAAADmwRu46kji2HrpWASyrnwYDK5mtD),...). Hướng dẫn sẽ dùng phần mềm Blender, lý thuyết có thể áp dụng với bất kì công cụ nào khác hoạt động tương tự.
- Nên sử dụng kèm phần mềm xử lý hình ảnh 2D ([photoshop](https://www.adobe.com/vn_vi/products/photoshop/landpa.html?sdid=GVTYXXRQ&mv=search&mv2=paidsearch&ef_id=CjwKCAiAlKrYBhBuEiwA4o3xowGojXtnMrDBKmL0hpw7fhz9vRrUdWJk-ZrcPL_aJoMa5srKT5ZGnRoCqsYQAvD_BwE:G:s&s_kwcid=AL!3085!3!708103332652!e!!g!!photoshop!21537535815!165604689077&gad_source=1&gad_campaignid=21537535815&gbraid=0AAAAADoVWmRRRu4NZ5Yb4qjX8x2AQa8hL&gclid=CjwKCAiAlKrYBhBuEiwA4o3xowGojXtnMrDBKmL0hpw7fhz9vRrUdWJk-ZrcPL_aJoMa5srKT5ZGnRoCqsYQAvD_BwE), [Gimp](https://www.gimp.org/), [Krita](https://krita.org/en/),...)

### _Những thứ bổ sung, không có cũng được:_
- _Ghế ngồi tốt, vị trí ngồi đủ ánh sáng, thoáng khí_
- _Cà phê, hương trầm kết hợp nhạc thiền_
- _Quan trọng nhất là Tâm tịnh, Công không được ngủ. Ăn chay được thì càng tốt_
- _Vận may_
<img width="1182" height="821" alt="Ảnh chụp màn hình 2026-11-29 141354" src="https://github.com/user-attachments/assets/917888e7-9c38-47af-a303-3458908f8ce7" />

## I. Xử lý mô hình trong Blender:
- Không quan trọng các đồng chí lấy mô hình từ đâu (các chợ bán mô hình như [SketchFab](https://sketchfab.com/feed), [CgTrader](https://www.cgtrader.com/), [Meshy](https://www.meshy.ai/vi/discover?utm_source=google&utm_medium=cpc&utm_campaign=24408237559&utm_content=200277030614&utm_term=meshy&gad_source=1&gad_campaignid=24408237559&gbraid=0AAAABBAU5agq8JzXH-hKwT-fDp595clz9&gclid=CjwKCAiAlKrYBhBuEiwA4o3xoy_d9v3GmjHUz9jryK6syMuy6TsGf8mcUTyVzVUdBB_nY50XlAKRehoC1YEQAvD_BwE),... hay tự các đồng chí dựng lại).
  **Sau khi xong bước này, tối thiểu chúng ta phải có khối 3D (Mesh) hoàn chỉnh và texture-map (nếu có)**
### Xử lý khối:
1. Tỷ lệ kích thước:
- Áp dụng đúng tỉ lệ kích thước của mô hình ngay từ đầu sẽ tiết kiệm thời gian cho các bước sau và tránh gặp lỗi khi áp dụng các giả lập vật lý khác.
- Sử dụng mô hình cơ thể người có sẵn trong game để làm chuẩn:
- Bước 1: Mở phần tạo nhân vật trong game, Mở bảng chọn "Material Editor"

<img width="1920" height="601" alt="HoneySelect2-2026-11-29-14-52-53-UI" src="https://github.com/user-attachments/assets/a57a7741-c518-4d21-9145-79a851955e48" />

  
- Bước 2: Tìm và lấy mô hình cơ thể nhân vật, ta sẽ được một file có đuôi ".obj" trong thư mục UserData\MaterialEditor:

<img width="1920" height="547" alt="HoneySelect2-2026-11-29-14-54-30-UI" src="https://github.com/user-attachments/assets/07f9d192-6c80-42e6-9a74-4330b03592ba" />


- Bước 3: Kéo thả mô hình cơ thể đó vào Blender, sẽ hiện ra bảng tùy chọn, hãy đảm bảo mục "Scale" là 1:



https://github.com/user-attachments/assets/a4802fac-074e-4626-b058-8a3d9e583843



<img width="626" height="430" alt="Ảnh chụp màn hình 2026-11-29 144645" src="https://github.com/user-attachments/assets/b2d365e9-8242-4778-9769-d3a5f84fd551" />

 Nếu được các cụ phù hộ thì bạn sẽ thấy một thứ như thế này:
 
 <img width="761" height="1079" alt="Ảnh chụp màn hình 2026-11-29 144913" src="https://github.com/user-attachments/assets/5752af49-c26b-4c8d-b970-d0c9c24eee12" />

 **Từ giờ các đồng chí sẽ sử dụng mô hình cơ thể này như một cái thước, các vật thể khác sẽ điều chỉnh kích thước và vị trí theo mô hình cơ thể này.**

 Với những mô hình được tải về từ trên mạng, việc đưa vào Blender cũng tương tự như làm với mô hình cơ thể vừa rồi.
 
 Để điều chỉnh vị trí và kích thước mô hình, hãy chọn chúng bằng chuột phải hoặc kéo thả, sau đó bấm G để di chuyển, bấm S để thay đổi kích thước.
 
 Sau khi có kết quả mong muốn, nhấn Ctrl + A và chọn "All Transforms" để đưa "Scale" về 1
 
 [xem thêm hướng dẫn sử dụng Blender](https://www.google.com/search?q=h%C6%B0%E1%BB%9Bng+d%E1%BA%ABn+blender&oq=h%C6%B0%E1%BB%9Bng+d%E1%BA%ABn+blender&gs_lcrp=EgZjaHJvbWUyBggAEEUYOTIHCAEQABiABDIICAIQABgWGB4yCAgDEAAYFhgeMggIBBAAGBYYHjIICAUQABgWGB4yCAgGEAAYFhgeMggIBxAAGBYYHjIICAgQABgWGB4yCAgJEAAYFhge0gEIMzQ4MGowajeoAgCwAgA&sourceid=chrome&source=chrome.ob&ie=UTF-8)

https://github.com/user-attachments/assets/df89d268-0a3c-4a8e-8adf-3bd7c29cf4a4

2. Đảm bảo tất cả các Modifier đã được áp dụng:
   Chọn hình cây cờ - lê màu xanh ở bên phải, sẽ mở bảng Modifier.
   
<img width="1902" height="565" alt="Ảnh chụp màn hình 2026-11-29 151928" src="https://github.com/user-attachments/assets/89cc9236-7cd5-49f4-ac1f-23e874a0c599" />

Chọn dấu chư V ở cạnh hình cái Camera rồi chọ Apply:

<img width="329" height="228" alt="Ảnh chụp màn hình 2026-11-29 152153" src="https://github.com/user-attachments/assets/8aa5d174-78c9-43c3-b986-cefed490663b" />

**Về cơ bản thì khối của vật thể đã có thể đưa sang bước tiếp theo**

### [Texture](https://colorme.vn/library/texture-map) (nếu có)

1. **Nếu mô hình đang sử dụng các texture map đã được lưu dưới dạng các file ảnh (.png, .jpg,...), đồng chí có thể chuyển luôn sang bước tiếp theo.**
2. **Nếu mô hình đang sử dụng các [Procedure Texture ](https://colorme.vn/library/procedural), thì đồng chí tìm đời nó cái mô hình khác đi cho nhẹ đầu.**

   Không, tôi đùa đấy, hãy Bake chúng nó đi, đơn giản lắm, có hướng dẫn ở [đây](https://www.youtube.com/watch?v=EOqqPkdZeEo) này.

## Xuất file:
Chọn đối các đối tượng cần xuất, sau đó mở File -> Export -> FBX 

<img width="831" height="718" alt="Ảnh chụp màn hình 2026-11-29 161956" src="https://github.com/user-attachments/assets/a49009ca-fc20-46b4-8322-4fdfc9b7950f" />

Đặt tên và điểu chỉnh các tùy chọn phù hợp:

<img width="827" height="909" alt="Ảnh chụp màn hình 2026-11-29 162300" src="https://github.com/user-attachments/assets/844a6b75-bbe5-4245-b5c9-4bdd6a0cad81" />

Kết quả:
File .fbx chứa mô hình và các texture map.

<img width="925" height="229" alt="Ảnh chụp màn hình 2026-11-29 162626" src="https://github.com/user-attachments/assets/6b9b1bd6-be9d-4648-8dbd-463c898b8b5e" />


## II. Chuyển đổi dữ liệu trong Unity Engine:
### Chuẩn bị công cụ:
- Tải, cài đặt và xem hướng dẫn về Unity tại [đây](https://unity.com/vn)
- Tải mã nguồn (source code) dự án Modding Tool của tác giả hooh tại [đây](https://github.com/hooh-hooah/ModdingTool) (hãy đảm bảo bạn đã cài [Git](https://www.youtube.com/watch?v=gxYajhD2bOE) trong máy)
- Có thể clone repo hoặc tải file .zip

  Giải nén file .zip vừa tải, ta có thư mục ModdingTool-0.7.0
  
   <img width="698" height="94" alt="Ảnh chụp màn hình 2026-11-29 155927" src="https://github.com/user-attachments/assets/75062a1a-3788-4874-9a7a-1e8df0404415" />

Mở thư mục đó ra và sao chép nội dung trên thanh địa chỉ.

<img width="1424" height="165" alt="Ảnh chụp màn hình 2026-11-29 160922" src="https://github.com/user-attachments/assets/5c4777b7-4de9-47dc-8026-5b7e19b0b099" />

- Mở Unity Hub, chọn nút Add và chọn "Add project from disk"

  <img width="1269" height="199" alt="Ảnh chụp màn hình 2026-11-29 160542" src="https://github.com/user-attachments/assets/86eae828-984f-49e7-9bb5-c1f811513206" />

- Khi bảng chọn hiện ra, dán nội dung vừa sao chép vào thanh địa chỉ, nhấn Enter để bảng chọn tìm tới địa chỉ đó, sau đó chọn nút Open

<img width="1268" height="469" alt="Ảnh chụp màn hình 2026-11-29 161045" src="https://github.com/user-attachments/assets/d4c298b9-acba-4efe-8e69-fa0ad5f29e15" />

- Lúc này trên Unity Hub sẽ hiện ra tên của Project, nhấn hai lần chuột trái để mở nó ra:

<img width="1269" height="241" alt="Ảnh chụp màn hình 2026-11-29 161241" src="https://github.com/user-attachments/assets/cca94e16-ef04-4d19-9128-47f80c170179" />

- **Giao diện trong Unity Engine**

<img width="1919" height="1079" alt="Ảnh chụp màn hình 2026-11-29 162832" src="https://github.com/user-attachments/assets/f68b5fa3-b53d-4aa3-b35d-6bcb88e296e9" />

### Tạo game [Prefab](https://www.youtube.com/watch?v=PjAcWUTgMuQ)

- Đầu tiên là tạo một thư mục lớn chứa tất cả các tài nguyên: nhấn chuột phải vào bảng Project nơi chứa các thư mục, chọn Creat -> Folder 

<img width="1266" height="857" alt="Ảnh chụp màn hình 2026-11-29 163006" src="https://github.com/user-attachments/assets/72202afd-69fa-493b-89c5-af508246f47d" />


- Đặt một tên bất kì (tôi sẽ để là LacLac)

<img width="487" height="182" alt="Ảnh chụp màn hình 2026-11-29 163308" src="https://github.com/user-attachments/assets/6dc94dc6-6073-405e-b4ba-7cc1663bced4" />

- Mở thư mục đó ra, tạo tiếp một thư mục theo cách tương tự để chứa model, texture, material và đặt một tên bất kì (tôi sẽ để là assets)

<img width="302" height="157" alt="Ảnh chụp màn hình 2026-11-29 163757" src="https://github.com/user-attachments/assets/3bf6b99c-f1c1-4f4a-a2dc-9da530cda960" />

- Mở thư mục đó ra và kéo thả file .fbx cùng các texture map đã có vào cửa sổ Project:

https://github.com/user-attachments/assets/dcedebaf-8f4c-4774-9eaf-a0956c759f47

- Chọn model, sau đó chọn Extract Materials để tách Material ra khỏi mode

  <img width="1648" height="1040" alt="Ảnh chụp màn hình 2026-11-29 164304" src="https://github.com/user-attachments/assets/04bc387d-45dd-42d9-ae7f-a6bd8533a8bd" />
- Kết quả:

 <img width="1067" height="180" alt="Ảnh chụp màn hình 2026-11-29 164551" src="https://github.com/user-attachments/assets/087e0316-cc82-4d28-aa9e-8cd8edb97bd8" />

**Lúc này ta có thể điểu chỉnh Material theo ý muốn, nội dung đoạn này khá rộng, các đồng chí nên tự tìm hiểu, hoặc đợi tôi tạo một bài viết khác.**

- Kéo thả Model lên bảng Hierachy để tạo Game Project:

  <img width="1385" height="825" alt="Ảnh chụp màn hình 2026-11-29 164803" src="https://github.com/user-attachments/assets/e66e88b4-bb8d-4be9-b00b-e7ceedc0de3a" />

- Chọn Game Project đó rồi chọn Layer phù hợp, hệ thống ánh sáng của Studio khi sử dụng Plugin Graphic sẽ được quản lý một phần bởi các Layer. _Đoạn này ai không hiểu thì vào discord mà hỏi thêm hoặc là đợi tôi làm một bài hướng dẫn khác về Graphic Plugin của Hanmen_    **(-_-)** 

  <img width="1916" height="725" alt="Ảnh chụp màn hình 2026-11-29 164958" src="https://github.com/user-attachments/assets/969df04e-fa3c-477a-a2a0-0fe1fa2ec98e" />

- Quay trở lại thư mục LacLac, tạo một thư mục mới để chứa các [prefab](https://www.youtube.com/watch?v=PjAcWUTgMuQ), đặt tên thư mục là: prefabs

  <img width="1103" height="241" alt="Ảnh chụp màn hình 2026-11-29 165632" src="https://github.com/user-attachments/assets/edd2972b-0339-4b8d-a7d7-41bba38d997e" />

- mở thư mục prefabs, kéo thả game object vào đó rồi chọn Original Prefab. Ta được một prefab sẵn sàng cho việc chuyển đổi thành file .zipmod:

  <img width="552" height="838" alt="Ảnh chụp màn hình 2026-11-29 170115" src="https://github.com/user-attachments/assets/6db20552-3eb8-4a68-8dfb-91b5c2786662" />

<img width="460" height="191" alt="Ảnh chụp màn hình 2026-11-29 170103" src="https://github.com/user-attachments/assets/1f21a33c-fdec-4959-8e2e-bc5515317f48" />

### Tạo File .zipmod 
- Quay trở lại thư mục Laclac, nhấn chuột trái và chọn Mod XML Template -> Studio Map and Item

<img width="1121" height="912" alt="Ảnh chụp màn hình 2026-11-29 170642" src="https://github.com/user-attachments/assets/8ff07d39-c876-4be0-a966-9eb006f5daef" />

- Ta sẽ có một file .sxml có tên mod

<img width="392" height="166" alt="Ảnh chụp màn hình 2026-11-29 170950" src="https://github.com/user-attachments/assets/1fa634bf-ef97-4ea5-8c87-414417d645b9" />

- Mở file đó trong Visual Studio bằng cách chọn và nhấn Enter hoặc nhấn hai lần chuột trái, chúng ta sẽ có giao diện như thế này:

  <img width="1919" height="1079" alt="Ảnh chụp màn hình 2026-11-29 171217" src="https://github.com/user-attachments/assets/e1bcce5a-daa2-4ffa-87d1-756ae8111a21" />

_**Nội dung sẽ được chia làm 3 khối:**_
- **Khối trên cùng:**

  <img width="873" height="83" alt="Ảnh chụp màn hình 2026-11-29 171402" src="https://github.com/user-attachments/assets/49a7f9ff-19dc-4600-be9f-24b03b1820c4" />

  dòng một để chương trình tìm tới các file Prefab đã được tạo ở bước trước đó
  
  dòng hai để tìm tới các ảnh thumbnail cho mod
  
  vì nãy giờ chúng ta lười tạo thumnail, cho nên tôi sẽ xóa dòng thứ hai đi 

- **Khối dưới cùng**

<img width="916" height="110" alt="Ảnh chụp màn hình 2026-11-29 171846" src="https://github.com/user-attachments/assets/18a5b7bf-a7ba-4502-8759-9b587d5de2e7" />

Các thông tin ở đây sẽ được hiển thị trong phần Metadata của KKManager, với mục đích phân biệt các mod, tác giả để hỗ trợ tìm kiếm và hiển thị nội dung mô tả.

Ngoài ra Guid còn là tên file .zipmod sau khi được build.

<img width="1909" height="449" alt="Ảnh chụp màn hình 2026-11-29 172345" src="https://github.com/user-attachments/assets/d630d752-0de5-4df3-8a8b-4097e9cbe65c" />

- **Khối ở giữa**
  
<img width="828" height="196" alt="Ảnh chụp màn hình 2026-11-29 172709" src="https://github.com/user-attachments/assets/0b4c988e-c204-463a-880d-3d6802188ed0" />

phần bigcategory - phân loại lớn: thường sẽ dùng để phân biệt mod của bạn với các tác giả khác. Ta sẽ thay id và name của mình vào đó:

<img width="390" height="41" alt="Ảnh chụp màn hình 2026-11-29 173328" src="https://github.com/user-attachments/assets/de19d56d-1430-49ee-9839-a30e47501ec1" />

midcategory - phân loại nhỏ hơn: thường dùng để phân biệt các loại mô hình của cùng một tác giả thành các nhóm khác nhau. Ta viết lại id của phần big-category rồi điền id và name riêng của mình vào đó:

<img width="570" height="40" alt="Ảnh chụp màn hình 2026-11-29 173634" src="https://github.com/user-attachments/assets/b7139bd3-39fb-4972-9190-e1ce2e68096a" />

studioitem - tên của đồ vật ta đã tạo: phần asset="example" sẽ được thay bằng  object="tên của prefab" trong Unity, phần Example Item sẽ được thay bằng tên của đồ vật mà chúng ta muốn xuất hiện trong Studio.

<img width="854" height="77" alt="Ảnh chụp màn hình 2026-11-29 175746" src="https://github.com/user-attachments/assets/15ddeabd-025c-4bb5-a203-3d2022368cb9" />


- **Dưới đây là nội dung file sau khi sửa và cách các phân loại và tên được xuất hiện trong Studio**

<img width="990" height="358" alt="Ảnh chụp màn hình 2026-11-29 182612" src="https://github.com/user-attachments/assets/ad497846-fb20-4a4a-b2ad-7551b3ea8006" />


<img width="1920" height="1080" alt="StudioNEOV2-2026-11-29-17-43-13-UI" src="https://github.com/user-attachments/assets/4f300f34-d20f-4770-be46-b09730303786" />

Nhấn Ctrl + S để lưu lại toàn bộ nội dung.

Trở về Unity, chọn nút Test Mod 

<img width="1509" height="1055" alt="Ảnh chụp màn hình 2026-11-29 180122" src="https://github.com/user-attachments/assets/7745f844-4154-4495-8b60-14a16683990a" />

**Nếu như nút Build Mod có màu xanh lá thì tức là bản mod của bạn đã sẵn sàng để được build.**


Nhấn nút Build Mod và đợi cho tới khi xuất hiện thông báo (có âm thanh đi kèm). Ta sẽ có một file .zipmod tại nơi chứa mã nguồn dự án

<img width="742" height="576" alt="Ảnh chụp màn hình 2026-11-29 180518" src="https://github.com/user-attachments/assets/bc555e1c-96f0-4666-ad5a-529526a3d242" />

Sao chép hoặc cắt dán file .zipmod này vào thư mục chứa các Mod khác của game. Sau đó mở Studio và kiểm tra bản mod của bạn đã được đưa vào hay chưa.

<img width="618" height="633" alt="Ảnh chụp màn hình 2026-11-29 181016" src="https://github.com/user-attachments/assets/a0517d5b-1d02-419b-9a80-4260025d834e" />

 _______________________________________________________
Nếu bạn đọc tới dòng này mà vẫn chưa tạo được mod thì do bạn đen rồi. Kiểm tra lại từ đầu xem có sai bước nào không. Nếu không thì qua discord để hỏi, vì có thể tôi quá gà nên đã bỏ sót chi tiết nào đó và câu hỏi của bạn sẽ giúp tôi biết đó là chi tiết nào.

Nói chung thì tài liệu này cũng chỉ hướng dẫn duy nhất việc đưa mô hình 3D vào trong Studio thôi. Có rất nhiều nội dung kiến thức xoay quanh không thể đề cập hết ở đây. Nhưng ít nhất tôi có để lại một vài từ khóa hoặc link tới các bài viết có nội dung liên quan. Bạn nên tự tìm hiểu. 

Chúc bạn may mắn.

# **Credit:**
**Tôi xin trắng trợ trơ tráo nhưng đầy trân trọng cảm ơn tới các đối tượng bị tôi đề cập ở đây (dù họ có muốn hay không)**
- Hồng Sơn vì ủng hộ cốc mì Hảo Hảo
- [Hooh](https://x.com/hooh_hooah) và cộng đồng Modder vì môi trường và công cụ họ tạo ra.
- Một hãng game đã đổi tên nào đó mà ai cũng biết
- Các trang web, cá nhân đã chia sẻ tài liệu, kiến thức được tôi sử dụng để bổ sung cho bài viết: Colorme.vn, Game Học, Việt Nguyễn, Sai Game
- Các nhãn hàng chưa bao giờ và sẽ không bao giờ tài trợ
- Cảm ơn mẹ thiên nhiên, cảm ơn nhân loại, cảm ơn Đảng và Nhà nước, cảm ơn các cháu thiếu nhi, cảm ơn tầng lớp lao động, cảm ơn các cô lao công và ông bảo vệ.

