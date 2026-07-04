# okkkkkkkakkkka
sssss6767sssssssssssss
```py
import asyncio
import winreg
from winsdk.windows.devices.geolocation import Geolocator


def toggle_windows_location(enable: bool):
    """Включает или выключает доступ к местоположению для приложений Windows."""
    value = "Allow" if enable else "Deny"

    # Пути в реестре к переключателям доступа геолокации для текущего пользователя
    registry_paths = [
        # Общий переключатель доступа к расположению
        r"Software\Microsoft\Windows\CurrentVersion\CapabilityAccessManager\ConsentStore\location",
        # Переключатель именно для классических приложений (Python, CMD, PowerShell)
        r"Software\Microsoft\Windows\CurrentVersion\CapabilityAccessManager\ConsentStore\location\NonPackaged",
    ]

    try:
        for path in registry_paths:
            with winreg.OpenKey(
                winreg.HKEY_CURRENT_USER, path, 0, winreg.KEY_SET_VALUE
            ) as key:
                winreg.SetValueEx(key, "Value", 0, winreg.REG_SZ, value)

        state = "ВКЛЮЧЕНА 🟢" if enable else "ОТКЛЮЧЕНА 🔴"
        print(f"[Система] Геолокация {state}")
        return True

    except PermissionError:
        print(
            "❌ Ошибка: Недостаточно прав для изменения реестра. Запустите терминал от имени Администратора."
        )
        return False
    except Exception as e:
        print(f"❌ Ошибка при изменении настроек Windows: {e}")
        return False


async def get_precise_coordinates():
    """Основная логика получения координат (ваш тест)."""
    locator = Geolocator()
    locator.desired_accuracy_in_meters = 10

    print("🔄 Сканирование сетей Wi-Fi и определение координат...")
    pos = await locator.get_geoposition_async()

    lat = pos.coordinate.point.position.latitude
    lon = pos.coordinate.point.position.longitude

    print(f"\nРезультат теста: Широта {lat:.6f}, Долгота {lon:.6f}\n")


def run_location_test():
    print("--- Запуск теста геолокации ---")

    # 1. Автоматически ВКЛЮЧАЕМ геолокацию перед тестом
    toggle_windows_location(enable=True)

    try:
        # 2. Запускаем сам тест
        asyncio.run(get_precise_coordinates())

    finally:
        # 3. Автоматически ВЫКЛЮЧАЕМ геолокацию после теста в любом случае
        toggle_windows_location(enable=False)
        print("--- Тест завершен ---")


if __name__ == "__main__":
    run_location_test()

```
