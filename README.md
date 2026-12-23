### Custom Training YOLO26

# projenin oldugu yerde
poetry init 
komutu ile ayarlamaları yap. 
requires-python = ">=3.13,<4.0.0" yap.

Eklenmek istenen paketleri:
poetry add numpy pandas matplotlib opencv-python
poetry add ultralytics

Sonra file open folderdan custom_yolo26_train seç
VS Code'da terminali ac ve 

poetry env list

yaz

Sonra ipynb'yi aç orada kernel olarak custom_yolo26_train olanı seç. Python sürümü de 3.13.17 olan
