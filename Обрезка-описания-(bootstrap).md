```php
<?if (!empty($arResult['SECTION']) && $arResult['SECTION']['DESCRIPTION']):?>
 <?if (strlen(strip_tags($arResult['SECTION']['DESCRIPTION'])) < 1000):?>
   <div class="row">
      <div class="col-12">
        <div class="text-content">
          <?= $arResult['SECTION']['DESCRIPTION'] ?>
       </div>
      </div>
    </div>
  <?else:?>
   <div class="row">
      <div class="col-12">
        <div class="text-content">
          <div class="intro">
            <?= substr($arResult['SECTION']['DESCRIPTION'], 0, strpos($arResult['SECTION']['DESCRIPTION'], ' ', 500)) . '...'; ?>
         </div>                            
          <div class="collapse" id="collapse-infotext">
            <?= $arResult['SECTION']['DESCRIPTION'] ?>
         </div>
          <div class="text-right">
            <a class="read-more" data-toggle="collapse" href="#collapse-infotext">Читать далее</a>
          </div>
        </div>
      </div>
    </div>
  <?endif;?>
<?endif;?>  
```
```js
    $('#collapse-infotext').on('shown.bs.collapse', function () {
        $('.intro').hide();        
        $("a[href='#collapse-infotext']").text('Свернуть');
    });
 
    $('#collapse-infotext').on('hidden.bs.collapse', function () {
        $('.intro').show();    
        $("a[href='#collapse-infotext']").text('Читать далее');
    });
```