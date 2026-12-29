Last updated: 2026-12-06

# مكتبة openfoodfacts للغة APL

مكتبة openfoodfacts للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `openfoodfacts`.

## التثبيت

```
عمار مكتبة تحميل openfoodfacts
```

أو من داخل مشروعك:

```apl
استورد openfoodfacts
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `openfoodfacts`، فلازم تكون متسطبة:

```
pip install openfoodfacts
```

## الكلمات اللي بتضيفها

**232 عنصراً عربياً** (الدوال: 214، الثوابت: 18).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `وبينفودفاكتس_أنواع_API_إعداد` | `openfoodfacts.types.APIConfig` | دالة |
| `وبينفودفاكتس_أنواع_API_إعداد_تشيك_كريدينتيالس` | `openfoodfacts.types.APIConfig.check_credentials` | دالة |
| `وبينفودفاكتس_أنواع_API_إعداد_تشيك_وسير_اجينت` | `openfoodfacts.types.APIConfig.check_user_agent` | دالة |
| `وبينفودفاكتس_أنواع_API_فيرسيون` | `openfoodfacts.types.APIVersion` | دالة |
| `وبينفودفاكتس_أنواع_تاكسونومي_نوع` | `openfoodfacts.types.TaxonomyType` | دالة |
| `وبينفودفاكتس_أنواع_داتاسيت_نوع` | `openfoodfacts.types.DatasetType` | دالة |
| `وبينفودفاكتس_أنواع_فاسيت` | `openfoodfacts.types.Facet` | دالة |
| `وبينفودفاكتس_أنواع_فاسيت_فروم_نص_ور_ينوم` | `openfoodfacts.types.Facet.from_str_or_enum` | دالة |
| `وبينفودفاكتس_أنواع_فلافور` | `openfoodfacts.types.Flavor` | دالة |
| `وبينفودفاكتس_أنواع_فلافور_جلب_أساس_دومين` | `openfoodfacts.types.Flavor.get_base_domain` | دالة |
| `وبينفودفاكتس_أنواع_فلافور_جلب_فروم_سيرفير_دومين` | `openfoodfacts.types.Flavor.get_from_server_domain` | دالة |
| `وبينفودفاكتس_أنواع_فلافور_فروم_ضرب_نوع` | `openfoodfacts.types.Flavor.from_product_type` | دالة |
| `وبينفودفاكتس_أنواع_فلافور_هل_فود` | `openfoodfacts.types.Flavor.is_food` | دالة |
| `وبينفودفاكتس_أنواع_كاونتري` | `openfoodfacts.types.Country` | دالة |
| `وبينفودفاكتس_أنواع_لانج` | `openfoodfacts.types.Lang` | دالة |
| `وبينفودفاكتس_أنواع_نوتريتيون_V_3` | `openfoodfacts.types.NutritionV3` | دالة |
| `وبينفودفاكتس_أنواع_نوتريتيون_V_3_اجريجاتيد_ضبط` | `openfoodfacts.types.NutritionV3AggregatedSet` | دالة |
| `وبينفودفاكتس_أنواع_نوتريتيون_V_3_جلب_ينبوت_نوترينت` | `openfoodfacts.types.NutritionV3.get_input_nutrient` | دالة |
| `وبينفودفاكتس_أنواع_نوتريتيون_V_3_صفّي_ينبوت_سيتس` | `openfoodfacts.types.NutritionV3.filter_input_sets` | دالة |
| `وبينفودفاكتس_أنواع_نوتريتيون_V_3_نوترينت_اجريجاتيد` | `openfoodfacts.types.NutritionV3NutrientAggregated` | دالة |
| `وبينفودفاكتس_أنواع_نوتريتيون_V_3_نوترينت_ينبوت` | `openfoodfacts.types.NutritionV3NutrientInput` | دالة |
| `وبينفودفاكتس_أنواع_نوتريتيون_V_3_نوترينت_ينبوت_ينسور_قيمة_نص_هل_نوت_ان_صحيح_ور_عشري` | `openfoodfacts.types.NutritionV3NutrientInput.ensure_value_string_is_not_an_int_or_float` | دالة |
| `وبينفودفاكتس_أنواع_نوتريتيون_V_3_ينبوت_ضبط` | `openfoodfacts.types.NutritionV3InputSet` | دالة |
| `وبينفودفاكتس_أنواع_ينفيرونمينت` | `openfoodfacts.types.Environment` | دالة |
| `وبينفودفاكتس_ابي_API` | `openfoodfacts.api.API` | دالة |
| `وبينفودفاكتس_ابي_بارس_ينجريدينتس` | `openfoodfacts.api.parse_ingredients` | دالة |
| `وبينفودفاكتس_ابي_جلب_هتب_اوث` | `openfoodfacts.api.get_http_auth` | دالة |
| `وبينفودفاكتس_ابي_روبوتوف_ريساورك` | `openfoodfacts.api.RobotoffResource` | دالة |
| `وبينفودفاكتس_ابي_روبوتوف_ريساورك_بريديكت_لانج` | `openfoodfacts.api.RobotoffResource.predict_lang` | دالة |
| `وبينفودفاكتس_ابي_سيند_جسون_بوست_ريكويست` | `openfoodfacts.api.send_json_post_request` | دالة |
| `وبينفودفاكتس_ابي_سيند_جلب_ريكويست` | `openfoodfacts.api.send_get_request` | دالة |
| `وبينفودفاكتس_ابي_سيند_فورم_ورلينكوديد_بوست_ريكويست` | `openfoodfacts.api.send_form_urlencoded_post_request` | دالة |
| `وبينفودفاكتس_ابي_ضرب_ريساورك` | `openfoodfacts.api.ProductResource` | دالة |
| `وبينفودفاكتس_ابي_ضرب_ريساورك_بارس_ينجريدينتس` | `openfoodfacts.api.ProductResource.parse_ingredients` | دالة |
| `وبينفودفاكتس_ابي_ضرب_ريساورك_جلب` | `openfoodfacts.api.ProductResource.get` | دالة |
| `وبينفودفاكتس_ابي_ضرب_ريساورك_حدّث` | `openfoodfacts.api.ProductResource.update` | دالة |
| `وبينفودفاكتس_ابي_ضرب_ريساورك_سيرتش` | `openfoodfacts.api.ProductResource.search` | دالة |
| `وبينفودفاكتس_ابي_ضرب_ريساورك_سيليكت_يماج` | `openfoodfacts.api.ProductResource.select_image` | دالة |
| `وبينفودفاكتس_ابي_ضرب_ريساورك_نص_سيرتش` | `openfoodfacts.api.ProductResource.text_search` | دالة |
| `وبينفودفاكتس_ابي_ضرب_ريساورك_وبلود_يماج` | `openfoodfacts.api.ProductResource.upload_image` | دالة |
| `وبينفودفاكتس_ابي_فاسيت_ريساورك` | `openfoodfacts.api.FacetResource` | دالة |
| `وبينفودفاكتس_ابي_فاسيت_ريساورك_جلب` | `openfoodfacts.api.FacetResource.get` | دالة |
| `وبينفودفاكتس_ابي_فاسيت_ريساورك_جلب_برودوكتس` | `openfoodfacts.api.FacetResource.get_products` | دالة |
| `وبينفودفاكتس_ابي_فولكسونومي_ريساورك` | `openfoodfacts.api.FolksonomyResource` | دالة |
| `وبينفودفاكتس_ابي_فولكسونومي_ريساورك_أضف` | `openfoodfacts.api.FolksonomyResource.add` | دالة |
| `وبينفودفاكتس_ابي_فولكسونومي_ريساورك_احذف` | `openfoodfacts.api.FolksonomyResource.delete` | دالة |
| `وبينفودفاكتس_ابي_فولكسونومي_ريساورك_جلب` | `openfoodfacts.api.FolksonomyResource.get` | دالة |
| `وبينفودفاكتس_ابي_فولكسونومي_ريساورك_حدّث` | `openfoodfacts.api.FolksonomyResource.update` | دالة |
| `وبينفودفاكتس_ابي_نوتري_باترول_ريساورك` | `openfoodfacts.api.NutriPatrolResource` | دالة |
| `وبينفودفاكتس_ابي_نوتري_باترول_ريساورك_إنشاء_علم` | `openfoodfacts.api.NutriPatrolResource.create_flag` | دالة |
| `وبينفودفاكتس_ابي_نوتري_باترول_ريساورك_تشيك_اوث_ميثود` | `openfoodfacts.api.NutriPatrolResource.check_auth_method` | دالة |
| `وبينفودفاكتس_ابي_نوتري_باترول_ريساورك_جلب_أعلام` | `openfoodfacts.api.NutriPatrolResource.get_flags` | دالة |
| `وبينفودفاكتس_ابي_نوتري_باترول_ريساورك_جلب_أعلام_حسب_تيكيت_باتش` | `openfoodfacts.api.NutriPatrolResource.get_flags_by_ticket_batch` | دالة |
| `وبينفودفاكتس_ابي_نوتري_باترول_ريساورك_جلب_إحصاءات` | `openfoodfacts.api.NutriPatrolResource.get_stats` | دالة |
| `وبينفودفاكتس_ابي_نوتري_باترول_ريساورك_جلب_تيكيت` | `openfoodfacts.api.NutriPatrolResource.get_ticket` | دالة |
| `وبينفودفاكتس_ابي_نوتري_باترول_ريساورك_جلب_تيكيتس` | `openfoodfacts.api.NutriPatrolResource.get_tickets` | دالة |
| `وبينفودفاكتس_ابي_نوتري_باترول_ريساورك_جلب_علم` | `openfoodfacts.api.NutriPatrolResource.get_flag` | دالة |
| `وبينفودفاكتس_ابي_نوتري_باترول_ريساورك_حدّث_تيكيت_ستاتوس` | `openfoodfacts.api.NutriPatrolResource.update_ticket_status` | دالة |
| `وبينفودفاكتس_ابي_نوتري_باترول_ريساورك_ستاتوس` | `openfoodfacts.api.NutriPatrolResource.status` | دالة |
| `وبينفودفاكتس_باركود_كالكولات_تشيك_ديجيت` | `openfoodfacts.barcode.calculate_check_digit` | دالة |
| `وبينفودفاكتس_باركود_نورماليز_باركود` | `openfoodfacts.barcode.normalize_barcode` | دالة |
| `وبينفودفاكتس_باركود_يملك_فاليد_تشيك_ديجيت` | `openfoodfacts.barcode.has_valid_check_digit` | دالة |
| `وبينفودفاكتس_تاكسونومي_إنشاء_براند_تاكسونومي_مابينج` | `openfoodfacts.taxonomy.create_brand_taxonomy_mapping` | دالة |
| `وبينفودفاكتس_تاكسونومي_إنشاء_تاكسونومي_مابينج` | `openfoodfacts.taxonomy.create_taxonomy_mapping` | دالة |
| `وبينفودفاكتس_تاكسونومي_تاكسونومي` | `openfoodfacts.taxonomy.Taxonomy` | دالة |
| `وبينفودفاكتس_تاكسونومي_تاكسونومي_أضف` | `openfoodfacts.taxonomy.Taxonomy.add` | دالة |
| `وبينفودفاكتس_تاكسونومي_تاكسونومي_إلى_قاموس` | `openfoodfacts.taxonomy.Taxonomy.to_dict` | دالة |
| `وبينفودفاكتس_تاكسونومي_تاكسونومي_تكرار_نوديس` | `openfoodfacts.taxonomy.Taxonomy.iter_nodes` | دالة |
| `وبينفودفاكتس_تاكسونومي_تاكسونومي_جد_ديبيست_نوديس` | `openfoodfacts.taxonomy.Taxonomy.find_deepest_nodes` | دالة |
| `وبينفودفاكتس_تاكسونومي_تاكسونومي_جلب_لوكاليزيد_اسم` | `openfoodfacts.taxonomy.Taxonomy.get_localized_name` | دالة |
| `وبينفودفاكتس_تاكسونومي_تاكسونومي_فروم_قاموس` | `openfoodfacts.taxonomy.Taxonomy.from_dict` | دالة |
| `وبينفودفاكتس_تاكسونومي_تاكسونومي_فروم_مسار` | `openfoodfacts.taxonomy.Taxonomy.from_path` | دالة |
| `وبينفودفاكتس_تاكسونومي_تاكسونومي_فروم_نوع` | `openfoodfacts.taxonomy.Taxonomy.from_type` | دالة |
| `وبينفودفاكتس_تاكسونومي_تاكسونومي_فروم_ورل` | `openfoodfacts.taxonomy.Taxonomy.from_url` | دالة |
| `وبينفودفاكتس_تاكسونومي_تاكسونومي_مفاتيح` | `openfoodfacts.taxonomy.Taxonomy.keys` | دالة |
| `وبينفودفاكتس_تاكسونومي_تاكسونومي_نود` | `openfoodfacts.taxonomy.TaxonomyNode` | دالة |
| `وبينفودفاكتس_تاكسونومي_تاكسونومي_نود_أضف_بارينتس` | `openfoodfacts.taxonomy.TaxonomyNode.add_parents` | دالة |
| `وبينفودفاكتس_تاكسونومي_تاكسونومي_نود_إلى_قاموس` | `openfoodfacts.taxonomy.TaxonomyNode.to_dict` | دالة |
| `وبينفودفاكتس_تاكسونومي_تاكسونومي_نود_جلب_بارينتس_هيرارتشي` | `openfoodfacts.taxonomy.TaxonomyNode.get_parents_hierarchy` | دالة |
| `وبينفودفاكتس_تاكسونومي_تاكسونومي_نود_جلب_تشيلدرين_هيرارتشي` | `openfoodfacts.taxonomy.TaxonomyNode.get_children_hierarchy` | دالة |
| `وبينفودفاكتس_تاكسونومي_تاكسونومي_نود_جلب_سينونيمس` | `openfoodfacts.taxonomy.TaxonomyNode.get_synonyms` | دالة |
| `وبينفودفاكتس_تاكسونومي_تاكسونومي_نود_جلب_لوكاليزيد_اسم` | `openfoodfacts.taxonomy.TaxonomyNode.get_localized_name` | دالة |
| `وبينفودفاكتس_تاكسونومي_تاكسونومي_نود_هل_بارينت_من` | `openfoodfacts.taxonomy.TaxonomyNode.is_parent_of` | دالة |
| `وبينفودفاكتس_تاكسونومي_تاكسونومي_نود_هل_بارينت_من_أي` | `openfoodfacts.taxonomy.TaxonomyNode.is_parent_of_any` | دالة |
| `وبينفودفاكتس_تاكسونومي_تاكسونومي_نود_هل_تشيلد_من` | `openfoodfacts.taxonomy.TaxonomyNode.is_child_of` | دالة |
| `وبينفودفاكتس_تاكسونومي_تاكسونومي_نود_هل_تشيلد_من_أي` | `openfoodfacts.taxonomy.TaxonomyNode.is_child_of_any` | دالة |
| `وبينفودفاكتس_تاكسونومي_تاكسونومي_هل_بارينت_من_أي` | `openfoodfacts.taxonomy.Taxonomy.is_parent_of_any` | دالة |
| `وبينفودفاكتس_تاكسونومي_تاكسونومي_هل_تشيلد_من_أي` | `openfoodfacts.taxonomy.Taxonomy.is_child_of_any` | دالة |
| `وبينفودفاكتس_تاكسونومي_جلب_تاكسونومي` | `openfoodfacts.taxonomy.get_taxonomy` | دالة |
| `وبينفودفاكتس_تاكسونومي_طبّق_إلى_كانونيكال_يد` | `openfoodfacts.taxonomy.map_to_canonical_id` | دالة |
| `وبينفودفاكتس_تاكسونومي_هل_بريفيكسيد_قيمة` | `openfoodfacts.taxonomy.is_prefixed_value` | دالة |
| `وبينفودفاكتس_داتاسيت_جلب_داتاسيت` | `openfoodfacts.dataset.get_dataset` | دالة |
| `وبينفودفاكتس_داتاسيت_ضرب_داتاسيت` | `openfoodfacts.dataset.ProductDataset` | دالة |
| `وبينفودفاكتس_داتاسيت_ضرب_داتاسيت_عدد` | `openfoodfacts.dataset.ProductDataset.count` | دالة |
| `وبينفودفاكتس_وتيلس_URL_بويلدير` | `openfoodfacts.utils.URLBuilder` | دالة |
| `وبينفودفاكتس_وتيلس_URL_بويلدير_روبوتوف` | `openfoodfacts.utils.URLBuilder.robotoff` | دالة |
| `وبينفودفاكتس_وتيلس_URL_بويلدير_ستاتيك` | `openfoodfacts.utils.URLBuilder.static` | دالة |
| `وبينفودفاكتس_وتيلس_URL_بويلدير_سيرتش` | `openfoodfacts.utils.URLBuilder.search` | دالة |
| `وبينفودفاكتس_وتيلس_URL_بويلدير_فولكسونومي` | `openfoodfacts.utils.URLBuilder.folksonomy` | دالة |
| `وبينفودفاكتس_وتيلس_URL_بويلدير_كاونتري` | `openfoodfacts.utils.URLBuilder.country` | دالة |
| `وبينفودفاكتس_وتيلس_URL_بويلدير_نوتريباترول` | `openfoodfacts.utils.URLBuilder.nutripatrol` | دالة |
| `وبينفودفاكتس_وتيلس_URL_بويلدير_ورلد` | `openfoodfacts.utils.URLBuilder.world` | دالة |
| `وبينفودفاكتس_وتيلس_URL_بويلدير_يماج_ورل` | `openfoodfacts.utils.URLBuilder.image_url` | دالة |
| `وبينفودفاكتس_وتيلس_اسيت_دونلود_عنصر` | `openfoodfacts.utils.AssetDownloadItem` | دالة |
| `وبينفودفاكتس_وتيلس_اسيت_لودينج_استثناء` | `openfoodfacts.utils.AssetLoadingException` | دالة |
| `وبينفودفاكتس_وتيلس_بيرف_تيمير` | `openfoodfacts.utils.PerfTimer` | دالة |
| `وبينفودفاكتس_وتيلس_جسونل_تكرار` | `openfoodfacts.utils.jsonl_iter` | دالة |
| `وبينفودفاكتس_وتيلس_جسونل_تكرار_فب` | `openfoodfacts.utils.jsonl_iter_fp` | دالة |
| `وبينفودفاكتس_وتيلس_جلب_اسيت_فروم_ورل` | `openfoodfacts.utils.get_asset_from_url` | دالة |
| `وبينفودفاكتس_وتيلس_جلب_افتح_فن` | `openfoodfacts.utils.get_open_fn` | دالة |
| `وبينفودفاكتس_وتيلس_جلب_كاونتري_اسم` | `openfoodfacts.utils.get_country_name` | دالة |
| `وبينفودفاكتس_وتيلس_جلب_لوجير` | `openfoodfacts.utils.get_logger` | دالة |
| `وبينفودفاكتس_وتيلس_جلب_ملف_يتاج` | `openfoodfacts.utils.get_file_etag` | دالة |
| `وبينفودفاكتس_وتيلس_جلب_يماج_فروم_ورل` | `openfoodfacts.utils.get_image_from_url` | دالة |
| `وبينفودفاكتس_وتيلس_حمّل_جسون` | `openfoodfacts.utils.load_json` | دالة |
| `وبينفودفاكتس_وتيلس_دونلود_ملف` | `openfoodfacts.utils.download_file` | دالة |
| `وبينفودفاكتس_وتيلس_شاولد_دونلود_ملف` | `openfoodfacts.utils.should_download_file` | دالة |
| `وبينفودفاكتس_وتيلس_فولد_إلى_اسي_ترانسلات_تابل_ويثاوت_ينسيرتيون_ديليتيون` | `openfoodfacts.utils.fold_to_ascii.TranslateTableWithoutInsertionDeletion` | دالة |
| `وبينفودفاكتس_وتيلس_فولد_إلى_اسي_فولد` | `openfoodfacts.utils.fold_to_ascii.fold` | دالة |
| `وبينفودفاكتس_وتيلس_فولد_إلى_اسي_فولد_ويثاوت_ينسيرتيون_ديليتيون` | `openfoodfacts.utils.fold_to_ascii.fold_without_insertion_deletion` | دالة |
| `وبينفودفاكتس_وتيلس_فيتش_يتاج` | `openfoodfacts.utils.fetch_etag` | دالة |
| `وبينفودفاكتس_وتيلس_كونفيجور_روت_لوجير` | `openfoodfacts.utils.configure_root_logger` | دالة |
| `وبينفودفاكتس_وتيلس_نص_جلب_تاج` | `openfoodfacts.utils.text.get_tag` | دالة |
| `وبينفودفاكتس_وتيلس_نص_ريبلاك_لانج_بريفيكس` | `openfoodfacts.utils.text.replace_lang_prefix` | دالة |
| `وبينفودفاكتس_وتيلس_نص_ستريب_اكسينتس` | `openfoodfacts.utils.text.strip_accents` | دالة |
| `وبينفودفاكتس_وتيلس_نص_ستريب_كونسيكوتيف_هيفينس` | `openfoodfacts.utils.text.strip_consecutive_hyphens` | دالة |
| `وبينفودفاكتس_وتيلس_يماج_دونلود_عنصر` | `openfoodfacts.utils.ImageDownloadItem` | دالة |
| `وبينفودفاكتس_وكر_OCR_بارسينج_استثناء` | `openfoodfacts.ocr.OCRParsingException` | دالة |
| `وبينفودفاكتس_وكر_OCR_ريجيكس` | `openfoodfacts.ocr.OCRRegex` | دالة |
| `وبينفودفاكتس_وكر_OCR_فول_نص_انوتاتيون` | `openfoodfacts.ocr.OCRFullTextAnnotation` | دالة |
| `وبينفودفاكتس_وكر_OCR_فول_نص_انوتاتيون_برينت` | `openfoodfacts.ocr.OCRFullTextAnnotation.pprint` | دالة |
| `وبينفودفاكتس_وكر_OCR_فول_نص_انوتاتيون_جلب_كلمات_فروم_ينديسيس` | `openfoodfacts.ocr.OCRFullTextAnnotation.get_words_from_indices` | دالة |
| `وبينفودفاكتس_وكر_OCR_فول_نص_انوتاتيون_جلب_كلمات_ين_اري` | `openfoodfacts.ocr.OCRFullTextAnnotation.get_words_in_area` | دالة |
| `وبينفودفاكتس_وكر_OCR_فول_نص_انوتاتيون_جلب_لانجواجيس` | `openfoodfacts.ocr.OCRFullTextAnnotation.get_languages` | دالة |
| `وبينفودفاكتس_وكر_OCR_فول_نص_انوتاتيون_ديتيكت_ورينتاتيون` | `openfoodfacts.ocr.OCRFullTextAnnotation.detect_orientation` | دالة |
| `وبينفودفاكتس_وكر_OCR_فيتور` | `openfoodfacts.ocr.OCRFeature` | دالة |
| `وبينفودفاكتس_وكر_OCR_فيلد` | `openfoodfacts.ocr.OCRField` | دالة |
| `وبينفودفاكتس_وكر_OCR_نتيجة` | `openfoodfacts.ocr.OCRResult` | دالة |
| `وبينفودفاكتس_وكر_OCR_نتيجة_برينت` | `openfoodfacts.ocr.OCRResult.pprint` | دالة |
| `وبينفودفاكتس_وكر_OCR_نتيجة_جلب_ساف_سيرتش_انوتاتيون` | `openfoodfacts.ocr.OCRResult.get_safe_search_annotation` | دالة |
| `وبينفودفاكتس_وكر_OCR_نتيجة_جلب_طابق_باوندينج_بوكس` | `openfoodfacts.ocr.OCRResult.get_match_bounding_box` | دالة |
| `وبينفودفاكتس_وكر_OCR_نتيجة_جلب_فاك_انوتاتيونس` | `openfoodfacts.ocr.OCRResult.get_face_annotations` | دالة |
| `وبينفودفاكتس_وكر_OCR_نتيجة_جلب_فول_نص` | `openfoodfacts.ocr.OCRResult.get_full_text` | دالة |
| `وبينفودفاكتس_وكر_OCR_نتيجة_جلب_فول_نص_كونتيجواوس` | `openfoodfacts.ocr.OCRResult.get_full_text_contiguous` | دالة |
| `وبينفودفاكتس_وكر_OCR_نتيجة_جلب_كلمات_فروم_ينديسيس` | `openfoodfacts.ocr.OCRResult.get_words_from_indices` | دالة |
| `وبينفودفاكتس_وكر_OCR_نتيجة_جلب_كلمات_ين_اري` | `openfoodfacts.ocr.OCRResult.get_words_in_area` | دالة |
| `وبينفودفاكتس_وكر_OCR_نتيجة_جلب_لابيل_انوتاتيونس` | `openfoodfacts.ocr.OCRResult.get_label_annotations` | دالة |
| `وبينفودفاكتس_وكر_OCR_نتيجة_جلب_لانجواجيس` | `openfoodfacts.ocr.OCRResult.get_languages` | دالة |
| `وبينفودفاكتس_وكر_OCR_نتيجة_جلب_لوجو_انوتاتيونس` | `openfoodfacts.ocr.OCRResult.get_logo_annotations` | دالة |
| `وبينفودفاكتس_وكر_OCR_نتيجة_جلب_نص` | `openfoodfacts.ocr.OCRResult.get_text` | دالة |
| `وبينفودفاكتس_وكر_OCR_نتيجة_جلب_نص_انوتاتيونس` | `openfoodfacts.ocr.OCRResult.get_text_annotations` | دالة |
| `وبينفودفاكتس_وكر_OCR_نتيجة_جلب_ورينتاتيون` | `openfoodfacts.ocr.OCRResult.get_orientation` | دالة |
| `وبينفودفاكتس_وكر_OCR_نتيجة_جينيراتيون_استثناء` | `openfoodfacts.ocr.OCRResultGenerationException` | دالة |
| `وبينفودفاكتس_وكر_OCR_نتيجة_فروم_جسون` | `openfoodfacts.ocr.OCRResult.from_json` | دالة |
| `وبينفودفاكتس_وكر_OCR_نتيجة_فروم_ورل` | `openfoodfacts.ocr.OCRResult.from_url` | دالة |
| `وبينفودفاكتس_وكر_OCR_نص_انوتاتيون` | `openfoodfacts.ocr.OCRTextAnnotation` | دالة |
| `وبينفودفاكتس_وكر_باراجراف` | `openfoodfacts.ocr.Paragraph` | دالة |
| `وبينفودفاكتس_وكر_باراجراف_جلب_كلمات_فروم_ينديسيس` | `openfoodfacts.ocr.Paragraph.get_words_from_indices` | دالة |
| `وبينفودفاكتس_وكر_باراجراف_جلب_كلمات_ين_اري` | `openfoodfacts.ocr.Paragraph.get_words_in_area` | دالة |
| `وبينفودفاكتس_وكر_باراجراف_جلب_لانجواجيس` | `openfoodfacts.ocr.Paragraph.get_languages` | دالة |
| `وبينفودفاكتس_وكر_باراجراف_جلب_نص` | `openfoodfacts.ocr.Paragraph.get_text` | دالة |
| `وبينفودفاكتس_وكر_باراجراف_ديتيكت_كلمات_ورينتاتيون` | `openfoodfacts.ocr.Paragraph.detect_words_orientation` | دالة |
| `وبينفودفاكتس_وكر_باراجراف_ديتيكت_ورينتاتيون` | `openfoodfacts.ocr.Paragraph.detect_orientation` | دالة |
| `وبينفودفاكتس_وكر_باوندينج_بولي` | `openfoodfacts.ocr.BoundingPoly` | دالة |
| `وبينفودفاكتس_وكر_باوندينج_بولي_جلب_ديريكتيون_فيكتور` | `openfoodfacts.ocr.BoundingPoly.get_direction_vector` | دالة |
| `وبينفودفاكتس_وكر_باوندينج_بولي_جلب_ديريكتيون_فيكتور_الفا_ديستانك` | `openfoodfacts.ocr.BoundingPoly.get_direction_vector_alpha_distance` | دالة |
| `وبينفودفاكتس_وكر_باوندينج_بولي_ديتيكت_ورينتاتيون` | `openfoodfacts.ocr.BoundingPoly.detect_orientation` | دالة |
| `وبينفودفاكتس_وكر_بلوك` | `openfoodfacts.ocr.Block` | دالة |
| `وبينفودفاكتس_وكر_بلوك_جلب_كلمات` | `openfoodfacts.ocr.Block.get_words` | دالة |
| `وبينفودفاكتس_وكر_بلوك_جلب_كلمات_فروم_ينديسيس` | `openfoodfacts.ocr.Block.get_words_from_indices` | دالة |
| `وبينفودفاكتس_وكر_بلوك_جلب_كلمات_ين_اري` | `openfoodfacts.ocr.Block.get_words_in_area` | دالة |
| `وبينفودفاكتس_وكر_بلوك_جلب_لانجواجيس` | `openfoodfacts.ocr.Block.get_languages` | دالة |
| `وبينفودفاكتس_وكر_بلوك_ديتيكت_كلمات_ورينتاتيون` | `openfoodfacts.ocr.Block.detect_words_orientation` | دالة |
| `وبينفودفاكتس_وكر_بلوك_ديتيكت_ورينتاتيون` | `openfoodfacts.ocr.Block.detect_orientation` | دالة |
| `وبينفودفاكتس_وكر_جلب_أساس_64_فروم_يماج` | `openfoodfacts.ocr.get_base64_from_image` | دالة |
| `وبينفودفاكتس_وكر_جلب_طابق_باوندينج_بوكس` | `openfoodfacts.ocr.get_match_bounding_box` | دالة |
| `وبينفودفاكتس_وكر_جلب_كلمات_ين_اري` | `openfoodfacts.ocr.get_words_in_area` | دالة |
| `وبينفودفاكتس_وكر_جلب_نص` | `openfoodfacts.ocr.get_text` | دالة |
| `وبينفودفاكتس_وكر_ديتيكتيد_بريك` | `openfoodfacts.ocr.DetectedBreak` | دالة |
| `وبينفودفاكتس_وكر_ديتيكتيد_بريك_جلب_قيمة` | `openfoodfacts.ocr.DetectedBreak.get_value` | دالة |
| `وبينفودفاكتس_وكر_ديتيكتيد_لانجواج` | `openfoodfacts.ocr.DetectedLanguage` | دالة |
| `وبينفودفاكتس_وكر_ساف_سيرتش_انوتاتيون` | `openfoodfacts.ocr.SafeSearchAnnotation` | دالة |
| `وبينفودفاكتس_وكر_ساف_سيرتش_انوتاتيون_ليكيليهود` | `openfoodfacts.ocr.SafeSearchAnnotationLikelihood` | دالة |
| `وبينفودفاكتس_وكر_سيمبول` | `openfoodfacts.ocr.Symbol` | دالة |
| `وبينفودفاكتس_وكر_سيمبول_ديتيكت_ورينتاتيون` | `openfoodfacts.ocr.Symbol.detect_orientation` | دالة |
| `وبينفودفاكتس_وكر_شغّل_وكر_عند_يماج_باتش` | `openfoodfacts.ocr.run_ocr_on_image_batch` | دالة |
| `وبينفودفاكتس_وكر_فاك_انوتاتيون` | `openfoodfacts.ocr.FaceAnnotation` | دالة |
| `وبينفودفاكتس_وكر_كلمة` | `openfoodfacts.ocr.Word` | دالة |
| `وبينفودفاكتس_وكر_كلمة_ديتيكت_ورينتاتيون` | `openfoodfacts.ocr.Word.detect_orientation` | دالة |
| `وبينفودفاكتس_وكر_كلمة_عند_سام_سطر` | `openfoodfacts.ocr.Word.on_same_line` | دالة |
| `وبينفودفاكتس_وكر_كومبوت_كلمات_اتحاد_باوندينج_بوكس` | `openfoodfacts.ocr.compute_words_union_bounding_box` | دالة |
| `وبينفودفاكتس_وكر_لابيل_انوتاتيون` | `openfoodfacts.ocr.LabelAnnotation` | دالة |
| `وبينفودفاكتس_وكر_لوجو_انوتاتيون` | `openfoodfacts.ocr.LogoAnnotation` | دالة |
| `وبينفودفاكتس_وكر_ليكيليهود` | `openfoodfacts.ocr.Likelihood` | دالة |
| `وبينفودفاكتس_وكر_نص_انوتاتيون_باج` | `openfoodfacts.ocr.TextAnnotationPage` | دالة |
| `وبينفودفاكتس_وكر_نص_انوتاتيون_باج_جلب_كلمات_فروم_ينديسيس` | `openfoodfacts.ocr.TextAnnotationPage.get_words_from_indices` | دالة |
| `وبينفودفاكتس_وكر_نص_انوتاتيون_باج_جلب_كلمات_ين_اري` | `openfoodfacts.ocr.TextAnnotationPage.get_words_in_area` | دالة |
| `وبينفودفاكتس_وكر_نص_انوتاتيون_باج_جلب_لانجواجيس` | `openfoodfacts.ocr.TextAnnotationPage.get_languages` | دالة |
| `وبينفودفاكتس_وكر_نص_انوتاتيون_باج_ديتيكت_كلمات_ورينتاتيون` | `openfoodfacts.ocr.TextAnnotationPage.detect_words_orientation` | دالة |
| `وبينفودفاكتس_وكر_ورينتاتيون_نتيجة` | `openfoodfacts.ocr.OrientationResult` | دالة |
| `وبينفودفاكتس_وكر_ورينتاتيون_نتيجة_إلى_جسون` | `openfoodfacts.ocr.OrientationResult.to_json` | دالة |
| `وبينفودفاكتس_وكر_يماج_ورينتاتيون` | `openfoodfacts.ocr.ImageOrientation` | دالة |
| `وبينفودفاكتس_يماجيس_جينيرات_جسون_وكر_مسار` | `openfoodfacts.images.generate_json_ocr_path` | دالة |
| `وبينفودفاكتس_يماجيس_جينيرات_جسون_وكر_ورل` | `openfoodfacts.images.generate_json_ocr_url` | دالة |
| `وبينفودفاكتس_يماجيس_جينيرات_يماج_مسار` | `openfoodfacts.images.generate_image_path` | دالة |
| `وبينفودفاكتس_يماجيس_جينيرات_يماج_ورل` | `openfoodfacts.images.generate_image_url` | دالة |
| `وبينفودفاكتس_يماجيس_دونلود_يماج` | `openfoodfacts.images.download_image` | دالة |
| `وبينفودفاكتس_يماجيس_قسّم_باركود` | `openfoodfacts.images.split_barcode` | دالة |
| `وبينفودفاكتس_يماجيس_كونفيرت_إلى_ليجاسي_ستشيما` | `openfoodfacts.images.convert_to_legacy_schema` | دالة |
| `وبينفودفاكتس_يماجيس_هل_جديد_يماج_ستشيما` | `openfoodfacts.images.is_new_image_schema` | دالة |
| `وبينفودفاكتس_يماجيس_يكستراكت_باركود_فروم_مسار` | `openfoodfacts.images.extract_barcode_from_path` | دالة |
| `وبينفودفاكتس_يماجيس_يكستراكت_باركود_فروم_ورل` | `openfoodfacts.images.extract_barcode_from_url` | دالة |
| `وبينفودفاكتس_يماجيس_يكستراكت_ساورك_فروم_ورل` | `openfoodfacts.images.extract_source_from_url` | دالة |
| `وبينفودفاكتس_ينجريدينتس_أضف_ينجريدينت_ين_تاكسونومي_فيلد` | `openfoodfacts.ingredients.add_ingredient_in_taxonomy_field` | دالة |
| `وبينفودفاكتس_وكر_OCR_فيتور_FACE_ديتيكتيون` | `openfoodfacts.ocr.OCRFeature.FACE_DETECTION` | ثابت |
| `وبينفودفاكتس_وكر_OCR_فيتور_LABEL_ديتيكتيون` | `openfoodfacts.ocr.OCRFeature.LABEL_DETECTION` | ثابت |
| `وبينفودفاكتس_وكر_OCR_فيتور_LOGO_ديتيكتيون` | `openfoodfacts.ocr.OCRFeature.LOGO_DETECTION` | ثابت |
| `وبينفودفاكتس_وكر_OCR_فيتور_SAFE_سيرتش_ديتيكتيون` | `openfoodfacts.ocr.OCRFeature.SAFE_SEARCH_DETECTION` | ثابت |
| `وبينفودفاكتس_وكر_OCR_فيتور_TEXT_ديتيكتيون` | `openfoodfacts.ocr.OCRFeature.TEXT_DETECTION` | ثابت |
| `وبينفودفاكتس_وكر_ساف_سيرتش_انوتاتيون_ليكيليهود_VERY_ليكيلي` | `openfoodfacts.ocr.SafeSearchAnnotationLikelihood.VERY_LIKELY` | ثابت |
| `وبينفودفاكتس_وكر_ساف_سيرتش_انوتاتيون_ليكيليهود_VERY_ونليكيلي` | `openfoodfacts.ocr.SafeSearchAnnotationLikelihood.VERY_UNLIKELY` | ثابت |
| `وبينفودفاكتس_وكر_ساف_سيرتش_انوتاتيون_ليكيليهود_بوسيبل` | `openfoodfacts.ocr.SafeSearchAnnotationLikelihood.POSSIBLE` | ثابت |
| `وبينفودفاكتس_وكر_ساف_سيرتش_انوتاتيون_ليكيليهود_ليكيلي` | `openfoodfacts.ocr.SafeSearchAnnotationLikelihood.LIKELY` | ثابت |
| `وبينفودفاكتس_وكر_ساف_سيرتش_انوتاتيون_ليكيليهود_ونكنون` | `openfoodfacts.ocr.SafeSearchAnnotationLikelihood.UNKNOWN` | ثابت |
| `وبينفودفاكتس_وكر_ساف_سيرتش_انوتاتيون_ليكيليهود_ونليكيلي` | `openfoodfacts.ocr.SafeSearchAnnotationLikelihood.UNLIKELY` | ثابت |
| `وبينفودفاكتس_وكر_ليكيليهود_VERY_ليكيلي` | `openfoodfacts.ocr.Likelihood.VERY_LIKELY` | ثابت |
| `وبينفودفاكتس_وكر_ليكيليهود_VERY_ونليكيلي` | `openfoodfacts.ocr.Likelihood.VERY_UNLIKELY` | ثابت |
| `وبينفودفاكتس_وكر_ليكيليهود_بوسيبل` | `openfoodfacts.ocr.Likelihood.POSSIBLE` | ثابت |
| `وبينفودفاكتس_وكر_ليكيليهود_ليكيلي` | `openfoodfacts.ocr.Likelihood.LIKELY` | ثابت |
| `وبينفودفاكتس_وكر_ليكيليهود_ونكنون` | `openfoodfacts.ocr.Likelihood.UNKNOWN` | ثابت |
| `وبينفودفاكتس_وكر_ليكيليهود_ونليكيلي` | `openfoodfacts.ocr.Likelihood.UNLIKELY` | ثابت |
| `وبينفودفاكتس_يماجيس_AWS_S3_BASE_URL` | `openfoodfacts.images.AWS_S3_BASE_URL` | ثابت |
