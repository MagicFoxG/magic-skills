<h1 align="center">Magic Skills</h1>

<p align="center">
  Скиллы для 3D-моделирования через промптинг в OpenAI Codex<br>
  <a href="./magic-model-create/SKILL.md"><strong>Создание модели по фото</strong></a>
  &nbsp;·&nbsp;
  <a href="./magic-model-refine/SKILL.md"><strong>Доработка модели</strong></a>
</p>

## Пример до и после

Слева 3D-модель, которую GPT-6.3 создала по фотографии без скиллов. Справа та же модель после вызова `$magic-model-refine`.

<p align="center">
  <a href="./docs/images/vesta/reference.png"><img src="./docs/images/vesta/reference.png" width="420" alt="Референс — фотография белой LADA Vesta ДПС с синей полосой, вид спереди в три четверти"></a>
  <br>
  <sub>Референс из интернета</sub>
</p>

<table>
  <thead>
    <tr>
      <th width="50%" align="center">До · GPT-6.3 без скилла</th>
      <th width="50%" align="center">После · <code>$magic-model-refine</code></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="./docs/images/vesta/before.png"><img src="./docs/images/vesta/before.png" width="100%" alt="До правки — угловатая линия крыши, прямые стойки и резкие грани переднего бампера"></a></td>
      <td><a href="./docs/images/vesta/after.png"><img src="./docs/images/vesta/after.png" width="100%" alt="После правки — плавный профиль крыши, скруглённые зеркала и более цельный контур фар и бампера"></a></td>
    </tr>
  </tbody>
</table>

## Как использовать

Чтобы установить оба скилла, отправьте в Codex следующий запрос.

```text
Установи из GitHub-репозитория
MagicFoxG/magic-skills оба скилла
из папок magic-model-create
и magic-model-refine.
```

GPT сам может решить использовать или нет конкректный скилл. Но его можно вызвать вручную.

### [`$magic-model-create`](./magic-model-create/SKILL.md)

Приложите фото референса или чертёж. Опишите что это изображено на референсе.

```text
$magic-model-create
Создай 3D-модель автомобиля по фото.
Сверь силуэт и пропорции кузова.
Проработай арки, фары, зеркала и швы.
Покажи модель с ракурса исходного фото
и переднюю часть крупным планом.
```

### [`$magic-model-refine`](./magic-model-refine/SKILL.md)

Опишите какую модель нужно исправить в проекте и приложите референс.

```text
$magic-model-refine
Доработай модель по фотографии.
Убери гранёность крыши, стоек и арок.
Уточни форму зеркал, фар и переходов
от передних крыльев к бамперу.
Сохрани габариты, положение колёс
и окраску кузова.
Проверь плавность бликов на кузове.
Покажи оба варианта с одной камеры.
```
