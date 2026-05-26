# grub_backup

### Створюємо папку для бекапу
```
mkdir -p ~/grub_backup
```

### Копіюємо файл конфігурації
```
cp /etc/default/grub ~/grub_backup/
```

### Копіюємо всю папку з темами
```
cp -r /boot/grub/themes ~/grub_backup/
```
## Як відновити
Поверни файли на місце:

### Копіюємо конфіг
```
sudo cp ~/grub_backup/grub /etc/default/grub
```

### Копіюємо тему (створи директорію, якщо її немає)
```
sudo mkdir -p /boot/grub/themes
sudo cp -r ~/grub_backup/themes/* /boot/grub/themes/
```

**Онови GRUB:**
    ```
    sudo grub-mkconfig -o /boot/grub/grub.cfg
    ```
