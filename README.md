# Sterownik Silnika DC z Arduino Uno

Prosty sterownik silnika DC oparty na Arduino Uno, umożliwiający kontrolę prędkości i kierunku obrotów silnika przy użyciu potencjometru.

## Opis projektu

Projekt umożliwia płynną regulację prędkości silnika DC w zakresie od -100% do 100% (z możliwością zmiany kierunku obrotów) oraz zatrzymania silnika (0%). Wartość sterowania jest odczytywana z potencjometru podłączonego do pinu analogowego A0.

## Podłączenia

### Potencjometr
| Potencjometr | Arduino |
|---|---|
| Środkowy pin | A0 |
| Pozostałe piny | 5V / GND |

### Sterownik silnika L293D
| L293D | Arduino |
|---|---|
| Pin 1 (Enable) | 5V |
| Pin 2 (Input 1) | D7 (kierunek 1) |
| Pin 4, 5 (GND) | GND |
| Pin 8 (VCC2) | 5V |
| Pin 3 (Output 1) | Silnik (+) |
| Pin 6 (Input 2) | D8 (kierunek 2) |
| Pin 7 (Output 2) | Silnik (-) |

### Silnik DC
| Silnik | L293D |
|---|---|
| (+) | Pin 3 (Output 1) |
| (-) | Pin 6 (Output 2) |

## Komponenty
- Arduino Uno
- Sterownik silników L293D
- Silnik DC
- Potencjometr (10kΩ)
- Przewody połączeniowe

## Instalacja

1. Skopiuj kod do edytora Arduino IDE
2. Wybierz płytkę: **Arduino Uno** (*Narzędzia → Płytka*)
3. Wybierz port port COM (*Narzędzia → Port*)
4. Kliknij **Prześlij** (Upload)

## Działanie

- **Potencjometr w pozycji środkowej**: silnik zatrzymany (0%)
- **Potencjometr w prawą stronę**: silnik obraca się w przód (0-100%)
- **Potencjometr w lewą stronę**: silnik obraca się w tył (0-100%)
- **Monitor szeregowy**: wyświetla aktualny procent sterowania oraz wartość PWM

## Monitor szeregowy

Wartość prędkości i kierunku jest wyświetlana w Monitorze szeregowym Arduino IDE (prędkość 9600 baud):
