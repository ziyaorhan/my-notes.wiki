# Command Line

Linux'ta kullanılan temel komut satırları:

1. [echo](#echo)
2. [date](#date)
3. [whoami](#whoami)
4. [pwd](#pwd)
5. [cd](#cd)
6. [ls](#ls)

### echo 
Türden bağımsız değişken metinlerini ekrana yazdırmaya yarar. 
```bash
ziya@zy-pc:~$ echo Merhaba Linux
Mehaba Linux
ziya@zy-pc:~$
}
```

# [⬆️](#command-line)

### date
Sistemin mevcut tarih, saat ve zaman dilimini ekrana yazdırır.
```bash
ziya@zy-pc:~$ date
Pzt 11 Oca 2021 05:12:55 +03
ziya@zy-pc:~$
}
```

# [⬆️](#command-line)

### whoami
Mevcut Linux kullanıcı adını ekrana yazdırır.
```bash
ziya@zy-pc:~$ whoami
ziya
ziya@zy-pc:~$
}
```

# [⬆️](#command-line)

### pwd
**Print Working Directory** Linux'ta herşey dosyadır(file). Her dosya hiyerarşik bir dizin ağacında(directory tree) yer alır. Bu dosya sisteminin(filesystem) ilk dizini kök(root) dizin olarak adlandırılır. Kök dizin çok sayıda başka dizin ve dosyaları içerir. Bu dosya ve dizinlerin adresleri(location) ise yol(path) olarak adlandırılır. pwd komutu isminden de anlaşılacağı üzere çalışma yolunu yazdırır.
```bash
ziya@zy-pc:~$ pwd
/home/ziya
ziya@zy-pc:~$
}
```
burada /home dizininin root dizinin içinde yer aldığını ve slash simgesinin root dizinin temsil ettiğini unutmamak gerekir.

# [⬆️](#command-line)

### cd
**Change Directory** cd komutu ile istediğimiz dizine gidebilir, dizinler arasında gezinebiliriz. Bir önceki komutta path'in neyi ifade ettiğini belirtmiştik. Bir path mutlak(salt, absolute) ve göreli(relative) olmak üzere iki şekilde ifade edilebilir.  Mesela;  kök dizininden itibaren, hiyerarşik olarak sırasıyla; home, ziya, Belgeler içerisindeki Fizik dizinine gitmek istediğimizi farzedelim. Eğer şuanda kök dizininde bulunuyorsak Fizik dizinine gidebilmek için `/home/ziya/Belgeler/Fizik` path'ini kullanmalıyız. Buna **absolute path** denir. Ancak şuanda ziya dizininde isek hedef dizine gitmek için path'in tamamını kullanmamıza gerek yoktur. Sadece `Belgeler/Fizik` path'ini kullanmamız yeterli olacaktır. Buna da **relative path** denir. 
```bash
ziya@zy-pc:~$ cd /home/ziya/Belgeler/Fizik
ziya@zy-pc:~/Belgeler/Fizik$
}
```
```bash
ziya@zy-pc:~$ cd Belgeler/Fizik
ziya@zy-pc:~/Belgeler/Fizik$
}
```
Dizinler arasında dolaşırken, mutlak ve göreli pathleri yazarak hedef dizine ulaşmanın zahmetinden kurtulmak için bazı kısayollar vardır: `cd /` root dizine götürür. `cd ~` varsayılan dizine götürür.  `cd ..` hiyerarşik olarak bir üst dizine çıkmamızı sağlar. `cd -` mevcut dizinden önce bulunduğumuz dizine götürür.
```bash
Dizin: /Home/ziya/Belgeler/Fizik
ziya@zy-pc:~/Belgeler/Fizik$ cd /
Dizin: /
ziya@zy-pc:/$
}
```
```bash
Dizin: /
ziya@zy-pc:/$ cd ~
Dizin: /Home/ziya
ziya@zy-pc:~$
}
```
```bash
Dizin: /Home/ziya
ziya@zy-pc:~$ cd ..
Dizin: /Home
ziya@zy-pc:/home$
}
```
```bash
Dizin: /Home
ziya@zy-pc:/home$ cd -   
Dizin: /Home/ziya 
ziya@zy-pc:~$
}
```

# [⬆️](#command-line)

### ls
**List Directories** `cd` komutu ile dizinler arasında dolaşabiliyorduk. Herhangi bir dizinde nelerin bulunduğunu görebilmek için ise `ls` komutunu kullanırız. `ls` komutu bir dizindeki alt dizinleri ve dosyaları listeler.
#### <u>**Not:**</u> 
Komut satırlarının yanında yer alan karakterler **_flags, arguments, options_** gibi farklı isimlerle adlandırılır. İlgili komutun farklı biçimlerde kullanılmasını sağlar.


# [⬆️](#command-line)
# [⬅️](../wiki/The-Shell)  [➡️]() 