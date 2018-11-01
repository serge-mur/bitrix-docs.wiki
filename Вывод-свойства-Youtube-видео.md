```php
<?foreach($arResult["ITEMS"] as $arItem):?>
	<?
	$this->AddEditAction($arItem['ID'], $arItem['EDIT_LINK'], CIBlock::GetArrayByID($arItem["IBLOCK_ID"], "ELEMENT_EDIT"));
	$this->AddDeleteAction($arItem['ID'], $arItem['DELETE_LINK'], CIBlock::GetArrayByID($arItem["IBLOCK_ID"], "ELEMENT_DELETE"), array("CONFIRM" => GetMessage('CT_BNL_ELEMENT_DELETE_CONFIRM')));
	?>
	<div class="video-wrapper" id="<?=$this->GetEditAreaId($arItem['ID']);?>">
 
		<div class="image-block">
			<?if($arItem["PREVIEW_PICTURE"]):?>
				<img src="<?=$arItem["PREVIEW_PICTURE"]["SRC"]?>" alt="<?=$arItem["PREVIEW_PICTURE"]["ALT"]?>" title="<?=$arItem["PREVIEW_PICTURE"]["TITLE"]?>"/>
			<?else:?>
				<img src="<?=SITE_TEMPLATE_PATH?>/images/zaglushka.png" alt="" title=""/>
			<?endif;?>
		</div>
 
		<div class="content-block">
 
			<?if($arParams["DISPLAY_NAME"]!="N" && $arItem["NAME"]):?>
				<div class="title"><?=$arItem["NAME"]?></div>
			<?endif;?>			
 
			<?if($arParams["DISPLAY_DATE"]!="N" && $arItem["DISPLAY_ACTIVE_FROM"]):?>
				<div class="date">Опубликовано: <span><?=$arItem["DISPLAY_ACTIVE_FROM"]?></span></div>
			<?endif?>			
 
			<?if($arParams["DISPLAY_PREVIEW_TEXT"]!="N" && $arItem["PREVIEW_TEXT"]):?>
				<?=$arItem["PREVIEW_TEXT"];?>
			<?endif;?>			
 
		</div>
 
		<?
			$urlVideo = $arItem["PROPERTIES"]["LINK"]["VALUE"];
			preg_match('%(?:youtube(?:-nocookie)?\.com/(?:[^/]+/.+/|(?:v|e(?:mbed)?)/|.*[?&]v=)|youtu\.be/)([^"&?/ ]{11})%i', $urlVideo, $matches);
			$idVideo = $matches[1];
		?>		
 
		<a href="//www.youtube.com/embed/<?=$idVideo?>" class="detail-link fancy-link" data-fancybox></a>
 
	</div>
 
<?endforeach;?>
```