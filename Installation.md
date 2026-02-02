## Сборка из исходного кода

### Простоя установка
```bash
git clone https://github.com/lotos-linux/hypr-dock.git
cd hypr-dock
make get
make build
make install
```
_*Первая компиляция может занимать неприлично много времени из за линковки gtk3_

### Cобрать и установить только hypr-dock или hypr-alttab
```bash
make build-dock
make install-dock
```
```bash
make build-alttab
make install-alttab
```

### Удаление
```bash
make uninstall
```

### Полный список целей make
- `make get` - получить зависимости
- `make build` - скомпилировать все
- `make build-dock` - скомпилировать hypr-dock
- `make build-alttab` - скомпилировать hypr-alttab
- `make install` - установить все
- `make install-dock` - установить hypr-dock
- `make install-alttab` - установить hypr-alttab
- `make uninstall` - удалить все
- `make exec` - запустить без установки с фалагом -dev, можно сказать портабл режим, создает dev папку с конфигами и копирует туда дефолт конфиги
