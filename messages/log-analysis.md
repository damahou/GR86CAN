# Analysis of several logs
## Number of IDs: 69.
## Total IDs:
  0x002, 0x01C, 0x040, 0x041, 0x044, 0x045, 0x046, 0x118,
  0x138, 0x139, 0x13A, 0x13B, 0x13C, 0x143, 0x145, 0x146,
  0x151, 0x153, 0x155, 0x157, 0x16A, 0x22D, 0x240, 0x241,
  0x2D2, 0x328, 0x32B, 0x330, 0x332, 0x33A, 0x33B, 0x342,
  0x345, 0x346, 0x347, 0x390, 0x393, 0x39A, 0x3A2, 0x3A7,
  0x3AC, 0x3D5, 0x3D9, 0x500, 0x501, 0x506, 0x509, 0x50B,
  0x513, 0x517, 0x546, 0x640, 0x651, 0x652, 0x654, 0x658,
  0x660, 0x663, 0x68C, 0x68D, 0x6B1, 0x6BB, 0x6DF, 0x6E1,
  0x6E2, 0x6FB, 0x6FC, 0x7D6, 0x7DE
## IDs by bus:
- `AS`:
    - ID count: 15.
    - IDs:
      0x040, 0x118, 0x138, 0x139, 0x328, 0x390, 0x393, 0x3A7, 0x3AC, 0x546,
      0x651, 0x660, 0x68C, 0x68D, 0x6BB
- `B`:
    - ID count: 44.
    - IDs:
      0x040, 0x041, 0x118, 0x138, 0x139, 0x13B, 0x13C, 0x143, 0x146, 0x241,
      0x2D2, 0x328, 0x32B, 0x330, 0x332, 0x33A, 0x33B, 0x345, 0x390, 0x393,
      0x39A, 0x3A2, 0x3A7, 0x3AC, 0x3D9, 0x500, 0x506, 0x509, 0x50B, 0x517,
      0x640, 0x651, 0x652, 0x654, 0x660, 0x663, 0x68C, 0x68D, 0x6B1, 0x6DF,
      0x6E1, 0x6E2, 0x7D6, 0x7DE
- `C`:
    - ID count: 23.
    - IDs:
      0x002, 0x01C, 0x040, 0x138, 0x139, 0x13A, 0x13B, 0x13C, 0x143, 0x328,
      0x32B, 0x33A, 0x33B, 0x345, 0x390, 0x3AC, 0x3D5, 0x500, 0x501, 0x546,
      0x660, 0x68C, 0x6FB
- `EC`:
    - ID count: 37.
    - IDs:
      0x040, 0x041, 0x118, 0x138, 0x139, 0x13A, 0x13B, 0x13C, 0x146, 0x241,
      0x328, 0x32B, 0x330, 0x332, 0x33A, 0x345, 0x390, 0x393, 0x39A, 0x3AC,
      0x500, 0x513, 0x640, 0x651, 0x652, 0x654, 0x658, 0x660, 0x663, 0x68C,
      0x68D, 0x6B1, 0x6BB, 0x6E1, 0x6E2, 0x6FB, 0x6FC
- `PU1`:
    - ID count: 40.
    - IDs:
      0x040, 0x041, 0x044, 0x045, 0x046, 0x118, 0x138, 0x139, 0x13A, 0x13B,
      0x13C, 0x145, 0x146, 0x151, 0x153, 0x155, 0x157, 0x16A, 0x22D, 0x240,
      0x241, 0x2D2, 0x328, 0x32B, 0x33A, 0x342, 0x345, 0x346, 0x347, 0x390,
      0x393, 0x3A2, 0x3AC, 0x3D5, 0x500, 0x501, 0x658, 0x660, 0x68C, 0x68D
- `PU2`:
    - ID count: 1.
    - IDs:
      0x6FC
## Exclusive IDs:
- `AS`:
    - ID count: 0.
    - IDs:
- `B`:
    - ID count: 8.
    - IDs:
      0x3D9, 0x506, 0x509, 0x50B, 0x517, 0x6DF, 0x7D6, 0x7DE
- `C`:
    - ID count: 2.
    - IDs:
      0x002, 0x01C
- `EC`:
    - ID count: 1.
    - IDs:
      0x513
- `PU1`:
    - ID count: 14.
    - IDs:
      0x044, 0x045, 0x046, 0x145, 0x151, 0x153, 0x155, 0x157, 0x16A, 0x22D,
      0x240, 0x342, 0x346, 0x347
- `PU2`:
    - ID count: 0.
    - IDs:

# Catalog
## 0x002
### Structure
- On buses: `C`
- From bus: `C`
- From module: **Unknown**
- DLC: 8
- Frequency: 100 Hz
- Active: `IGN`, `ENG`
- Invariance:
  > 0000000 0110010x 011100xx 0000xxx0 11xxxxxx 00000000 00000000 00000000
## 0x01C
### Structure
- On buses: `C`
- From bus: `C`
- From module: **Unknown**
- DLC: 8
- Frequency: 100 Hz
- Active: `IGN`, `ENG`
- Invariance:
  > 00000000 0110010x 00000011 10xxxxxx xxxxxxxx xxxxxxxx xxxxxxxx xxxxxxxx
## 0x040
### Structure
- On buses: `AS`, `B`, `C`, `EC`, `PU1`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 100 Hz. Some irregularities.
- Active: `IGN`, `ENG`    
- Invariance:
  > xxxxxxxx 0000xxxx xxxxxxxx 1000xxxx 00xxxxxx 00xxxxxx 00xxxxxx xxxxxxxx
### Data analysis
- `bint(0,4)`
    - `IGN` = 12 if `bint(4,4)` != 15 else 11.
    - `ENG` takes all values in unknown order. No correlation witn `bint(4,4)`.
- `bint(4,4)`
    - `IGN` 0-15 counter. Starts at 0.
    - `ENG` takes all values in unknown order.
- `bint(8,4)` = 0.
- `bint(12,4)` 0-15 counter. Starts at 1.
- `int(2,2,byteorder='little',mask=0x3FFF)` = rpm
- `bint(24,1)` = 1 if `N`. **Needs confirmation**. 
- `bint(25,1)` = 0
- `int(4,1)` = `int(5,1)` almost allways. Sometimes = `int(5,1)` - 1, generally
  when `int(5,1)` increases by 1 in the next frame with exceptions.
- `int(5,1)` = (% of gas pedal)\*2.55. **Needs confirmation**.
- `int(6,1)` = `bint(5,1)`.
- `bint(56,2)`
    - = 0 if gas pedal is pushed else 3
    - = 1 one frame before `int(5,1)` != 0.
    - = 2 two frames after `int(5,1)` == 0.
- `int(7,1,mask=0x3F)`
    - = 0x3F on `IGN`.
    - Lowering values from `ENG` and stabilizes to 3 during almost the
      coldstart.
    - At the end of coldstart, as rpm falls, this value raises to 
      approximately 7.
    - It falls when applying throttle and raises when rpm falls.
    - Probably related with an antipollution system. **Needs confirmation**
## 0x041
### Structure
- On buses: `B`, `EC`, `PU1`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 100 Hz. Some irregularities.
- Active: `IGN`, `ENG`    
- Invariance:
  > xxxxxxxx 0100xxxx xxxxxxxx x010xxxx xxxxxxxx 0010xxxx xxxxxxxx 00xx0xx0
### Data analysis
- `int(0,1)` **Unknown**. Probably flags. Highly oscillating graphics,
  specially `bint(4,4)`.
- `bint(8,4)` = 4, constant. **Unknown**
- `bint(12,4)` 0-15 counter.
- `int(2,2,order='little',mask=0x?FFF)`, where `?` = 0 or 1.
  **Unknown**. Probably related with engine torque.
- `bint(24,1)` = 1 if rpm < 2190 else 0. **Unknown**. 
- `int(4,2,order='little',mask=0x?FFF)`, where `?` = 0 or 1.
  **Unknown**. Probably related with Throttle opening on engine torque, with an
  unknown and non-obvious scale factor. Graphics similar to the published
  ones on ZN6, but at a different scale.
  > `int(2,1)` e `int(4,1)` clearly are the less significant parts of two
    rpm-correlated magnitudes. The graphics of boths magnitudes makes sense
    with the more significant parts showed before (?=0). Every other
    combination leads to too oscillating graphics.
- `int(6,1)` **Unknown**. It is another serious candidate to throttle opening
  percent but at an unknown scale.
- `int(7,1)` **Unknown**. Probably flags.
    - `bint(61,1)` **Unknown**. 
        - = 0 almost always. 
        - = 1 from just before 0,8sec
      engine cut off except one frame with rpm below 687 when it is 0.
    - `bint(62,1)` = 1 if A/C clutch is engaged else 0. **Needs confirmation**.
      Obtained data is compatible.
        - = 0 on `IGN` and early `ENG` stages.
        - = 1 from 3sec into `ENG`.
        - = 0 when accelerating above 1968rpm, =1 when the accelerator is
          released.
        - `bint(61,1)` =0 from just before 0,8sec engine cut off.

## 0x044
### Structure
- On buses: `PU1`
- From bus: `PU1` 
- From module: **Unknown**
- DLC: 8
- Frequency: 100 Hz
- Active: `IGN`, `ENG`
- Invariance:
  > 00000000 0010xxxx xxxxxxxx 0xx0xxxx xxxxxxxx xxxxxxxx xxxxxxxx xxxxxxxx

## 0x045
### Structure
- On buses: `PU1`
- From bus: `PU1`
- From module: **Unknown**
- DLC: 8
- Frequency: 100 Hz
- Active: `IGN`, `ENG`
- Invariance:
  > xxxxxxxx 0000xxxx xxxxxxxx 0010xxxx xxxxxxxx 0000000x 00000000 00000000

## 0x046
### Structure
- On buses: `PU1`
- From bus: `PU1`
- From module: **Unknown**
- DLC: 8
- Frequency: 100 Hz
- Active: `IGN`, `ENG`
- Invariance:
  > 0xxxxxxx 0xxxxxxx 0xxxxxxx 0000xxxx xxxxxxxx xxxxxxxx xxxxxxxx xxxxxxxx

## 0x118
### Structure
- On buses: `AS`, `B`, `EC`, `PU1`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 50 Hz
- Active: `IGN`, `ENG`    
- Invariance:
  > xx1xxxxx 0000xxxx 00000000 00000xxx 00000000 010010xx 00000000 0x000x00

    `bint(0,2)` vale 2 en `IGN` y cambia a 1 240 ms después de iniciar `ENG`
    `bint(3,5)` `IGN`: contador 5-20 9seg, después contador 6-21
          - `ENG`: deja de ser un contador y toma todos los valores 2-22
              El dibujo es altamente oscilante. `bint(4,4)` también. Probablemente
              son flags.

    `bint(12,4)` contador 0-15
    `bint(29,3)` toma valores 0-5. Vale 0 un 51%. Gráfica oscilante. Vale 0 en `IGN`
    `bint(46,2)` toma valores 0-2. Vale 2 un 54%. Gráfica escalonada ascendente
    `bint(57,1)` Vale 0 un 88%. Vale 1 en `IGN` y 0 desde 500 ms de empezar `ENG`.
    `bint(61,1)` Vale lo mismo que `bint(57,1)`.



## 0x138
### Structure
- On buses: `AS`, `B`, `C`, `EC`, `PU1`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 50 Hz
- Active: `IGN`, `ENG`    
- Invariance:
  > 001xxxxx 0000xxxx xxxx00xx xxxxxxxx xxxxxxxx xxxxxxxx 00000000 00000000

## 0x139
### Structure
- On buses: `AS`, `B`, `C`, `EC`, `PU1`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 50 Hz
- Active: `IGN`, `ENG`    
- Invariance:
  > xxxxxxxx 0101xxxx 00000000 11100000 00001000 00000000 xxxxxxxx 0001x0xx

## 0x13A
### Structure
- On buses: `C`, `EC`, `PU1`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 50 Hz
- Active: `IGN`, `ENG`    
- Invariance:
  > 0xxxxxxx 0000xxxx 00000000 00000000 00000000 00000000 00000000 00000000

    `bint(0,12,order='little')` = `int(0,2,order='little',mask=0x7ff)`
    `bint(12,13,order='little')` = `int(1,3,order='little',mask=0x1fff0)` >> 4
    `bint(25,13,order='little')` = `int(3,2,order='little',mask=0x3ff7)` >> 1
    `bint(38,13,order='little')` = `int(4,3,order='little',mask=0x7ffc0)` >> 6
    `bint(51,13,order='little')` = `int(6,2,order='little',mask=0xfff8)` >> 3

## 0x13B
### Structure
- On buses: `B`, `C`, `EC`, `PU1`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 50 Hz
- Active: `IGN`, `ENG`    
- Invariance:
  > 0xxxxxxx 0000xxxx 00000000 00000000 11111111 11111111 xxxxxxxx xxxxxxxx

## 0x13C
### Structure
- On buses: `B`, `C`, `EC`, `PU1`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 50 Hz
- Active: `IGN`, `ENG`    
- Invariance:
  > xxxxxxxx 0000xxxx 000000xx 0000000x 00000000 00000000 0x000000 00000000

## 0x143
### Structure
- On buses: `B`, `C`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 50 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`    
- Invariance:
  > 010xxxxx 0000xxxx 00000000 00000000 00000000 00000000 00000000 00000000

## 0x145
### Structure
- On buses: `PU1`
- From bus: `PU1`
- From module: **Unknown**
- DLC: 8
- Frequency: 50 Hz
- Active: `IGN`, `ENG`
- Invariance:
  > 0xxxxxxx x000xxxx xxxxxxxx 0000xxxx xxxxxxxx xxxxxxxx xxxxxxxx xxxxxxxx

## 0x146
### Structure
- On buses: `B`, `EC`, `PU1`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 50 Hz
- Active: `IGN`, `ENG`    
- Invariance:
  > xxxxxxxx 000xxxxx xxxxxxxx 0100xxxx 00xxxxxx 000000xx 00000000 00000000

## 0x151
### Structure
- On buses: `PU1`
- From bus: `PU1`
- From module: **Unknown**
- DLC: 8
- Frequency: 50 Hz
- Active: ING, `ENG`
- Invariance:
  > xxxxxxxx xxxxxxxx 00000000 0000xxxx xxxxxxxx xxxxxxxx xxxxxxxx xxxxxxxx

## 0x153
### Structure
- On buses: `PU1`
- From bus: `PU1`
- From module: **Unknown**
- DLC: 8
- Frequency: 50 Hz
- Active: ING, `ENG`
- Invariance:
  > xxxxxxxx x00xxxxx 00xxxxxx xxxxxxxx xxxxxxxx xxxxxxxx xxxxxxxx xxxxxxxx

## 0x155
### Structure
- On buses: `PU1`
- From bus: `PU1`
- From module: **Unknown**
- DLC: 8
- Frequency: 50 Hz
- Active: ING, `ENG`
- Invariance:
  > xxxxxxxx 00000000 00000000 0001xxxx xxxxxxxx xxxxxxxx xxxxxxxx xxxxxxxx

## 0x157
### Structure
- On buses: `PU1`
- From bus: `PU1`
- From module: **Unknown**
- DLC: 8
- Frequency: 50 Hz
- Active: ING, `ENG`
- Invariance:
  > 11111111 11111111 00000000 0000xxxx xxxxxxxx xxxxxxxx xxxxxxxx xxxxxxxx

## 0x16A
### Structure
- On buses: `PU1`
- From bus: `PU1`
- From module: **Unknown**
- DLC: 8
- Frequency: 50 Hz
- Active: ING, `ENG`
- Invariance:
  > 011xxxxx 0000xxxx xxxxxxxx 00000000 00000000 00000000 00000000 00000000

## 0x22D
### Structure
- On buses: `PU1`
- From bus: `PU1`
- From module: **Unknown**
- DLC: 8
- Frequency: 20 Hz
- Active: ING, `ENG`
- Invariance:
  > 010xxxxx 0000xxxx 00000000 00000000 10000010 10001010 10000010 10001010

## 0x240
### Structure
- On buses: `PU1`
- From bus: `PU1`
- From module: **Unknown**
- DLC: 8
- Frequency: 20 Hz
- Active: ING, `ENG`
- Invariance:
  > xxxxxxxx 0001xxxx 00000000 x0x000x0 000xx000 00000000 0000x000 00000000

## 0x241
### Structure
- On buses: `B`, `EC`, `PU1`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 20 Hz
- Active: `IGN`, `ENG`    
- Invariance:
  > xxxxxxxx 0010xxxx xxxxxxxx 0000xxxx 00000000 x01000x0 00000000 00000000

## 0x2D2
### Structure
- On buses: `B`, `PU1`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 33.3 Hz
- Active: `IGN`, `ENG`    
- Invariance:
  > xxxxxxxx 0000xxxx 0100x000 00000000 xxx00000 00000000 00000000 00000000

## 0x328
### Structure
- On buses: `AS`, `B`, `C`, `EC`, `PU1`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 10 Hz
- Active: `IGN`, `ENG`    
- Invariance:
  > xxxxxxxx 0000xxxx 00000000 0000xxxx 0000000x 01000000 00000000 00000000

## 0x32B
### Structure
- On buses: `B`, `C`, `EC`, `PU1`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 10 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > 001xxxxx 0000xxxx 00000000 00000000 00000000 00000000 00000000 00000000

## 0x330
### Structure
- On buses: `B`, `EC`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 8.3 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > xxxxxxxx 0000xxxx 00000000 00000000 00000000 00000000 0xx00000 00000000

## 0x332
### Structure
- On buses: `B`, `EC`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 8.3 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > 0xxxxxxx 0000xxxx 00xx0000 00000000 00000000 000000xx 00000000 00000000

## 0x33A
### Structure
- On buses: `B`, `C`, `EC`, `PU1`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 8.3 Hz
- Active: `IGN`, `ENG`
- Invariance:
  > xxxxxxxx 0011xxxx 000000xx xxx000x0 00000000 00000000 00000000 00000000

## 0x33B
### Structure
- On buses: `B`, `C`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 8.3 Hz
- Active: `IGN`, `ENG`
- Invariance:
  > 0xxxxxxx 0000xxxx 00000000 00000000 00000000 00000000 00000000 00000000

## 0x342
### Structure
- On buses: `PU1`
- From bus: `PU1`
- From module: **Unknown**
- DLC: 8
- Frequency: 10 Hz
- Active: ING, `ENG`
- Invariance:
  > 010xxxxx 0000xxxx 00000000 00000000 00000000 00000000 00000000 00000000

## 0x345
### Structure
- On buses: `B`, `EC`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 10 Hz
- Active: `IGN`, `ENG`
- Invariance:
  > xxxxxxxx 0000xxxx 11000110 010xxxxx 01xxxxxx 00xxxxxx 1100xxxx 1xxxxxxx

## 0x346
### Structure
- On buses: `PU1`
- From bus: `PU1`
- From module: **Unknown**
- DLC: 8
- Frequency: 10 Hz
- Active: ING, `ENG`
- Invariance:
  > xxxxxxxx 0000xxxx xxxxxxxx xxxxxxxx x1111111 1100xxxx 1xx1xx11 x11x1xxx

## 0x347
### Structure
- On buses: `PU1`
- From bus: `PU1`
- From module: **Unknown**
- DLC: 8
- Frequency: 8,3 Hz
- Active: ING, `ENG`
- Invariance:
  > xx0xxxxx 0000xxxx 00000000 00xxxxxx 00000000 00000000 00000000 00000000

## 0x390
### Structure
- On buses: `AS`, `B`, `C`, `EC`, `PU1`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 10 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > xxxxxxxx 0000xxxx 00100111 00000000 1xxx1110 10010110 000100xx 00000000

## 0x393
### Structure
- On buses: `AS`, `B`, `EC`, `PU1`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 10 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > xxxxxxxx 0000xxxx 111x1xxx 0001xxxx xxxxxxxx 000000xx 00000000 00000000

## 0x39A
### Structure
- On buses: `B`, `EC`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 5 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > 00xxxxxx 0001xxxx 11111110 000000x1 11111110 010xxx11 00010010 00000000

## 0x3A2
### Structure
- On buses: `B`, `PU1`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 10 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > xxxxxxxx 0000xxxx 00011110 00110011 00000010 00000000 00000000 00000000

## 0x3A7
### Structure
- On buses: `AS`, `B`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 10 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > 101xxxxx 0000xxxx 00000000 00000010 00000000 00000000 00000000 00000000

## 0x3AC
### Structure
- On buses: `AS`, `B`, `C`, `EC`, `PU1`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 10 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > xxxxxxxx 0000xxxx 00000111 1xx00000 01000000 00010000 00x00000 00000000

## 0x3D5
### Structure
- On buses: `C`, `PU1`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 10 Hz
- Active: `IGN`, `ENG`
- Invariance:
  > 00000011 00100010 00000000 0000xxxx xxxxxxxx xxxxxxxx xxxxxxxx xxxxxxxx

## 0x3D9
### Structure
- On buses: `B`
- From bus: `B`
- From module: **Unknown**
- DLC: 8
- Frequency: 5 Hz
- Active: `IGN`, `ENG`
- Invariance:
  > 11xxxxxx 0000xxxx 00000000 00000000 00000000 00000000 00000000 00000000

## 0x500
### Structure
- On buses: `B`, `C`, `EC`, `PU1`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 2 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > 00000000 00xx0000 00000000 00000000 00000000 00000000 00000000 00000000

## 0x501
### Structure
- On buses: `C`, `PU1`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 2
- Frequency: 100 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > 00000000 00xx0000 00000000 00000000 00000000 00000000 00000000 00000000

## 0x506
### Structure
- On buses: `B`
- From bus: `B`
- From module: **Unknown**
- DLC: 8
- Frequency: 2 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > 00000000 00xx0000 00000000 00000000 00000000 00000000 00000000 00000000

## 0x509
### Structure
- On buses: `B`
- From bus: `B`
- From module: **Unknown**
- DLC: 8
- Frequency: 2 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > 00000000 00xx0000 00000000 00000000 00000000 00000000 00000000 00000000

## 0x50B
### Structure
- On buses: `B`
- From bus: `B`
- From module: **Unknown**
- DLC: 8
- Frequency: 2 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > 00000000 00xx0000 00000000 00000000 00000000 00000000 00000000 00000000

## 0x513
### Structure
- On buses: `EC`
- From bus: `EC`
- From module: **Unknown**
- DLC: 8
- Frequency: 2 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > 00000000 00x00000 00000000 00000000 00000000 00000000 00000000 00000000

## 0x517
### Structure
- On buses: `B`
- From bus: `B`
- From module: **Unknown**
- DLC: 8
- Frequency: 2 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > 00000000 00xx0000 00000000 00000000 00000000 00000000 00000000 00000000

## 0x546
### Structure
- On buses: `AS`, `C`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 1 Hz
- Active: `IGN`, `ENG`
- Invariance:
  > 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

## 0x640
### Structure
- On buses: `B`, `EC`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 0.84 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > 010xxxxx 0000xxxx 00000000 00000000 00000000 00000x00 00000000 00000000

## 0x651
### Structure
- On buses: `AS`, `B`, `EC`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 0.84 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > 101xxxxx 0000xxxx 00000101 00000000 00000000 00000000 00000000 01010000

## 0x652
### Structure
- On buses: `B`, `EC`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 0.84 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > x1xxxxxx 0000xxxx 00000011 00000000 00000000 00000x00 00000000 x00x0000

## 0x654
### Structure
- On buses: `B`, `EC`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 0.84 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > 01xxxxxx 0000xxxx 00000000 00000000 00000000 00000000 00000000 00000000
    

## 0x658
### Structure
- On buses: `EC`, `PU1`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 1 Hz
- Active: `IGN`, `ENG`
- Invariance:
  > 11111111 11111111 11111101 11111111 11111111 11111111 11111111 11111111

## 0x660
### Structure
- On buses: `AS`, `B`, `C`, `EC`, `PU1`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 2 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > 11111111 11111111 11111111 11111100 11111111 11111111 11100000 00000000

## 0x663
### Structure
- On buses: `B`, `EC`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 1 Hz
- Active: `IGN`, `ENG`
- Invariance:
  > 011xxxxx 0000xxxx 000x0x00 00000000 00000000 00000000 00000000 00000000

## 0x68C
### Structure
- On buses: `AS`, `B`, `C`, `EC`, `PU1`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 0.84 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > 1xxxxxxx 0000xxxx 00100010 00000000 00000000 00000000 00000000 00000000

## 0x68D
### Structure
- On buses: `AS`, `B`, `EC`, `PU1`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 1 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > 000xxxxx 0000xxxx 00011110 00110011 00000010 11111111 00011111 000000x0

## 0x6B1
### Structure
- On buses: `B`, `EC`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 0.84 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > 0xxxxxxx 0000xxxx 00x1x1x0 00xxxxxx 00xxxxxx 0000x000 0000x0x0 xx11xx1x

## 0x6BB
### Structure
- On buses: `AS`, `EC`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 0.84 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > 110xxxxx 0000xxxx 00000000 00000001 00000000 00000000 00000000 0000x0x0

## 0x6DF
### Structure
- On buses: `B`
- From bus: `B`
- From module: **Unknown**
- DLC: 8
- Frequency: 0.84 Hz
- Active: `SBY`, `ACC`, `IGN`, `ENG`
- Invariance:
  > 00000000 00000000 00000010 00000000 00000000 00000000 00000000 00000000

## 0x6E1
### Structure
- On buses: `B`, `EC`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 1 Hz
- Active: `IGN`, `ENG`
- Invariance:
  > 00000000 00000000 000000x1 00000000 00000000 xxx10000 00000000 00000000

## 0x6E2
### Structure
- On buses: `B`, `EC`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 1 Hz
- Active: `IGN`, `ENG`
- Invariance:
  > 00000000 00000000 xx001x00 xx1x1110 xx1x1110 xx1x11x0 xx1x1110 11111110

## 0x6FB
### Structure
- On buses: `C`, `EC`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 5
- Frequency: 1 Hz
- Active: `IGN`, `ENG`
- Invariance:
  > 0000xxxx xxxxxxxx xxxxxxxx xxxxxxxx 00000000

## 0x6FC
### Structure
- On buses: `EC`, `PU2`
- From bus: **Unknown**
- From module: **Unknown**
- DLC: 8
- Frequency: 10 Hz
- Active: `IGN`, `ENG`
- Invariance (`EC` 20250806):
  > 0000xxxx xxx1x11x xxxxx1xx x11x1xxx 0000000x 000xxxxx 0xxxxxxx 00000000
- Invariance (`PU1` 20251005. Before disconnecting battery):
  > 0000xxxx xxxxxxxx xxxxxxxx xxxxxxxx 00000000 000xxxxx 0xxxxxxx 00000000
    - The two first menssages in both logs are:
      ```
      01FFFFFF00014A00
      02FFFFFF00025400
      ```
    - From third message the invariance is,
      > `EC`:  0000xxxx 00010110 00000100 01101000 00000001 000xxxxx 0xxxxxxx 00000000
      > `PU1`: 0000xxxx 00000000 00000000 00000000 00000000 000xxxxx 0xxxxxxx 00000000

    - This is the only message present in `PU2`.
### Data
- `bint(4, 4)` is a 0-15 counter.

## 0x7D6
### Structure
- On buses: `B`
- From bus: `B`
- From module: **Unknown**
- DLC: 8
- Frequency:  Hz
- Active: `ACC`
- Invariance:
  > 00xx00xx x0x0xxxx 00xxx0xx 0xxxxx0x 00x00x00 00x0x000 000x000x 00xxxxx0

## 0x7DE
### Structure
- On buses: `B`
- From bus: `B`
- From module: **Unknown**
- DLC: 8
- Frequency:  Hz
- Active: `ACC`
- Invariance:
  > 00xx0xxx 0xxx00xx 0xxxx0xx xxxxx0xx xxxxxxxx 00xxxxxx xxxxxxxx xxxxxxxx
