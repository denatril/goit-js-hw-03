// Görev 1. slug oluşturucu



Bu görevi task-1.js dosyasında çalıştırın


Sorunu çözmeden önce, yeni bir terim tanımlayalım!

Slug terimi — okunabilir URL'ler oluşturmak için web geliştirmede kullanılan insan tarafından okunabilir benzersiz bir tanımlayıcıdır.

Örneğin, kullanıcının adres çubuğunda mysite.com/posts/1q8fh74tx adresini görmesi yerine, makalenin başlığından bir slug oluşturabilirsiniz. Sonuç olarak, adres daha okunabilir olacaktır: mysite.com/posts/arrays-for-beginners.

Slug — her zaman küçük harfli bir dizedir ve sözcükler tire ile ayrılmıştır.

Anladınız mı? Şimdi elimizdeki göreve devam edelim!

Makalenin başlığını, title parametresini alan ve bu dizeden oluşturulan slug'ı döndüren bir slugify(title) işlevi yazın.

title parametresinin değeri, sözcükleri yalnızca boşluklarla ayrılmış dizeler olacaktır.
Tüm slug karakterleri küçük harf olmalıdır.
Tüm slug kelimeler bir tire ile ayrılmalıdır.
Aşağıdaki kodu alın ve doğru çalışıp çalışmadığını kontrol etmek için fonksiyonunuzun tanımlanmasından sonra yapıştırın. Konsol, sonuçları gösterecektir.



console.log(slugify("Arrays for begginers")); // "arrays-for-begginers"
console.log(slugify("English for developer")); // "english-for-developer"
console.log(slugify("Ten secrets of JavaScript")); // "ten-secrets-of-javascript"
console.log(slugify("How to become a JUNIOR developer in TWO WEEKS")); // "how-to-become-a-junior-developer-in-two-weeks"



Bu kodu mentorunuzun kontrol etmesi için bırakın.



Mentor kontrol ederken nelere bakacaktır:

slugify(title) işlevi tanimlanir
slugify("Arrays for begginers") çağrısı "arrays-for-beginners" değerini verir
slugify(" English for developer") çağrısı "english-for-developer” sonucunu verir
slugify("Ten secrets of JavaScript") çağrısı "ten-secrets-of-javascript" sonucunu verir
slugify("How to become a JUNIOR developer in TWO WEEKS") çağrısı "how-to-become-a-junior-developer-in-two-weeks" sonucunu verir




// Görev 2. Dizi kompozisyonu



Bu görevi task-2.js dosyasında çalıştırın


Üç parametre alan makeArray adında bir fonksiyon yazın: firstArray, secondArray ve maxLength. Fonksiyon, firstArray'deki tüm elemanları ve ardından secondArray'deki tüm elemanları içeren yeni bir dizi oluşturmalıdır

Yeni dizideki eleman sayısı maxLength değerini aşarsa, fonksiyon dizinin maxLength değerindeki eleman uzunluğuna sahip bir kopyasını döndürmelidir.
Aksi takdirde, fonksiyon yeni dizinin tamamını döndürmelidir.
Aşağıdaki kodu alın ve doğru çalışıp çalışmadığını kontrol etmek için fonksiyonunuzun bildiriminden sonra yapıştırın. Konsol, çalışmanın sonuçlarını gösterecektir.



console.log(makeArray(["Mango", "Poly"], ["Ajax", "Chelsea"], 3)); // ["Mango", "Poly", "Ajax"]
console.log(makeArray(["Mango", "Poly", "Houston"], ["Ajax", "Chelsea"], 4)); // ["Mango", "Poly", "Houston", "Ajax"]
console.log(makeArray(["Mango"], ["Ajax", "Chelsea", "Poly", "Houston"], 3)); // ["Mango", "Ajax", "Chelsea"]
console.log(makeArray(["Earth", "Jupiter"], ["Neptune", "Uranus"], 2)); // ["Earth", "Jupiter"]
console.log(makeArray(["Earth", "Jupiter"], ["Neptune", "Uranus"], 4)); // ["Earth", "Jupiter", "Neptune", "Uranus"]
console.log(makeArray(["Earth", "Jupiter"], ["Neptune", "Uranus", "Venus"], 0)); // []



Bu kodu mentorunuzun kontrol etmesi için bırakın.



Mentor kontrol ederken nelere bakacaktır:

makeArray(firstArray, secondArray, maxLength)işlevi tanimlanir.
makeArray(["Mango", "Poly"], ["Ajax", "Chelsea"], 3) işlevi ["Mango", "Poly", "Ajax"] sonucunu verir
makeArray(["Mango", "Poly", "Houston"], ["Ajax", "Chelsea"], 4) işlevi ["Mango", "Poly", "Houston", "Ajax"] sonucunu verir
makeArray(["Mango"], ["Ajax", "Chelsea", "Poly", "Houston"], 3) işlevi ["Mango", "Ajax", "Chelsea"] sonucunu verir
makeArray(["Earth", "Jupiter"], ["Neptune", "Uranus"], 2) işlevi ["Earth", "Jupiter"] sonucunu verir
makeArray(["Earth", "Jupiter"], ["Neptune", "Uranus"], 4) işlevi ["Earth", "Jupiter", "Neptune", "Uranus"] sonucunu verir
makeArray(["Earth", "Jupiter"], ["Neptune", "Uranus", "Venus"], 0) işlevi [] sonucunu verir
makeArray() fonksiyonunun rastgele diziler ve rastgele bir sayı ile çağrılması doğru diziyi döndürür






// Görev 3. Bir sayı dizisini filtreleme



Bu görevi task-3.js dosyasında çalıştırın


Parametre olarak bir sayı dizisi ve bir değer alan bir filterArray(numbers, value) fonksiyonu yazın. Fonksiyon, numbers dizisinden yalnızca value değerinden büyük olan sayılardan oluşan yeni bir dizi döndürmelidir.



Özelliklerin içinde:

Eşleşen sayıları ekleyeceğiniz boş bir dizi oluşturun.
numbers dizisinin her bir öğesi üzerinde yineleme yapmak için bir döngü kullanın.
Her bir öğeyi kontrol etmek ve dizinize eklemek için döngü içindeki koşullu if ifadesini kullanın.
Sonuç olarak eşleşen sayıları içeren yeni dizinizi döndürün.
Aşağıdaki kodu alın ve doğru çalışıp çalışmadığını kontrol etmek için fonksiyonunuzun bildiriminden sonra yapıştırın. Konsol, çalışmanın sonuçlarını gösterecektir.



console.log(filterArray([1, 2, 3, 4, 5], 3)); // [4, 5]
console.log(filterArray([1, 2, 3, 4, 5], 4)); // [5]
console.log(filterArray([1, 2, 3, 4, 5], 5)); // []
console.log(filterArray([12, 24, 8, 41, 76], 38)); // [41, 76]
console.log(filterArray([12, 24, 8, 41, 76], 20)); // [24, 41, 76]



Bu kodu mentorunuzun kontrol etmesi için bırakın.


// Mentor kontrol listesi
Mentor kontrol ederken nelere bakacaktır:

filterArray(numbers, value) işlevi tanimlanir
filterArray([1, 2, 3, 4, 5], 3) işlevi [4, 5] sonucunu verir.
filterArray([1, 2, 3, 4, 5], 4) işlevi [5] sonucunu verir.
filterArray([1, 2, 3, 4, 5], 5) işlevi [] sonucunu verir.
filterArray([12, 24, 8, 41, 76], 38) işlevi [41, 76] sonucunu verir.
filterArray([12, 24, 8, 41, 76], 20) işlevi [24, 41, 76] sonucunu verir.
filterArray() işlevinin rastgele bir dizi ve bir sayı ile çağrılması doğru diziyi döndürür