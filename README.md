Last updated: 2026-12-11

# مكتبة colorspacious للغة APL

مكتبة colorspacious للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `colorspacious`.

## التثبيت

```
عمار مكتبة تحميل colorspacious
```

أو من داخل مشروعك:

```apl
استورد colorspacious
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `colorspacious`، فلازم تكون متسطبة:

```
pip install colorspacious
```

## الكلمات اللي بتضيفها

**92 عنصراً عربياً** (الدوال: 92، الثوابت: 0).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `كولورسباسياوس_باسيكس_CIEL_تش_إلى_CIE_لاب` | `colorspacious.basics.CIELCh_to_CIELab` | دالة |
| `كولورسباسياوس_باسيكس_CIE_لاب_إلى_CIEL_تش` | `colorspacious.basics.CIELab_to_CIELCh` | دالة |
| `كولورسباسياوس_باسيكس_CIE_لاب_إلى_كسيز10` | `colorspacious.basics.CIELab_to_XYZ100` | دالة |
| `كولورسباسياوس_باسيكس_C_سرجب` | `colorspacious.basics.C_srgb` | دالة |
| `كولورسباسياوس_باسيكس_C_لينير` | `colorspacious.basics.C_linear` | دالة |
| `كولورسباسياوس_باسيكس_XYZ_إلى_كسي_Y` | `colorspacious.basics.XYZ_to_xyY` | دالة |
| `كولورسباسياوس_باسيكس_تيست_XYZ_إلى_كسي_Y` | `colorspacious.basics.test_XYZ_to_xyY` | دالة |
| `كولورسباسياوس_باسيكس_تيست_س_RGB_1_إلى_س_RGB_1_لينير` | `colorspacious.basics.test_sRGB1_to_sRGB1_linear` | دالة |
| `كولورسباسياوس_باسيكس_تيست_س_RGB_1_لينير_إلى_كسيز10` | `colorspacious.basics.test_sRGB1_linear_to_XYZ100` | دالة |
| `كولورسباسياوس_باسيكس_تيست_كسيز10_إلى_CIE_لاب` | `colorspacious.basics.test_XYZ100_to_CIELab` | دالة |
| `كولورسباسياوس_باسيكس_س_RGB_1_إلى_س_RGB_1_لينير` | `colorspacious.basics.sRGB1_to_sRGB1_linear` | دالة |
| `كولورسباسياوس_باسيكس_س_RGB_1_لينير_إلى_س_RGB_1` | `colorspacious.basics.sRGB1_linear_to_sRGB1` | دالة |
| `كولورسباسياوس_باسيكس_س_RGB_1_لينير_إلى_كسيز10` | `colorspacious.basics.sRGB1_linear_to_XYZ100` | دالة |
| `كولورسباسياوس_باسيكس_كسي_Y_إلى_XYZ` | `colorspacious.basics.xyY_to_XYZ` | دالة |
| `كولورسباسياوس_باسيكس_كسيز10_إلى_CIE_لاب` | `colorspacious.basics.XYZ100_to_CIELab` | دالة |
| `كولورسباسياوس_باسيكس_كسيز10_إلى_س_RGB_1_لينير` | `colorspacious.basics.XYZ100_to_sRGB1_linear` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_اسيرت` | `colorspacious.transform_graph.assert_` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_بلاسيهولدير` | `colorspacious.transform_graph.Placeholder` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_بيرويس_الأقصر_باثس` | `colorspacious.transform_graph.pairwise_shortest_paths` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_ترانسفورم` | `colorspacious.transform_graph.Transform` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_ترانسفورم_جراف` | `colorspacious.transform_graph.TransformGraph` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_ترانسفورم_جراف_جلب_ترانسفورم` | `colorspacious.transform_graph.TransformGraph.get_transform` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_ترانسفورم_جراف_فرّغ_دوت` | `colorspacious.transform_graph.TransformGraph.dump_dot` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_ترانسفورم_كوارجس` | `colorspacious.transform_graph.transform_kwargs` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_تري_مدّد_مسار` | `colorspacious.transform_graph.try_extend_path` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_تريفيال_مسار` | `colorspacious.transform_graph.trivial_path` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_تشيك_كونكريت_نود` | `colorspacious.transform_graph.check_concrete_node` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_تشيك_مسار` | `colorspacious.transform_graph.check_path` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_تشيك_مسار_نود` | `colorspacious.transform_graph.check_path_node` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_تشيك_نود` | `colorspacious.transform_graph.check_node` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_تشيك_يدج` | `colorspacious.transform_graph.check_edge` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_تشيك_يدج_نود` | `colorspacious.transform_graph.check_edge_node` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_تيست_بيرويس_الأقصر_باثس` | `colorspacious.transform_graph.test_pairwise_shortest_paths` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_تيست_ترانسفورم` | `colorspacious.transform_graph.test_Transform` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_تيست_ترانسفورم_كوارجس` | `colorspacious.transform_graph.test_transform_kwargs` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_تيست_تري_مدّد_مسار` | `colorspacious.transform_graph.test_try_extend_path` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_تيست_تريفيال_مسار` | `colorspacious.transform_graph.test_trivial_path` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_تيست_تشيك_مسار` | `colorspacious.transform_graph.test_check_path` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_تيست_تشيك_نود` | `colorspacious.transform_graph.test_check_node` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_تيست_تشيك_يدج` | `colorspacious.transform_graph.test_check_edge` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_تيست_ريبلاك_قيم` | `colorspacious.transform_graph.test__replace_values` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_تيست_فيل_قيم_فروم` | `colorspacious.transform_graph.test__fill_values_from` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_تيست_كونكريتيز_مسار_نود` | `colorspacious.transform_graph.test_concretize_path_node` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_تيست_مسار_مطابقات` | `colorspacious.transform_graph.test_path_matches` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_ساف_يكوال` | `colorspacious.transform_graph.safe_equal` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_كونكريتيز_مسار_نود` | `colorspacious.transform_graph.concretize_path_node` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_مسار` | `colorspacious.transform_graph.Path` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_مسار_مطابقات` | `colorspacious.transform_graph.path_matches` | دالة |
| `كولورسباسياوس_ترانسفورم_جراف_يدج` | `colorspacious.transform_graph.Edge` | دالة |
| `كولورسباسياوس_جولد_قيم_سيكام_02_تيست_فيك` | `colorspacious.gold_values.CIECAM02TestVec` | دالة |
| `كولورسباسياوس_سيكام_02_J_تش_Q_مس_H` | `colorspacious.ciecam02.JChQMsH` | دالة |
| `كولورسباسياوس_سيكام_02_برودكاستينج_ماتفيك` | `colorspacious.ciecam02.broadcasting_matvec` | دالة |
| `كولورسباسياوس_سيكام_02_تشيك_راوندتريب` | `colorspacious.ciecam02.check_roundtrip` | دالة |
| `كولورسباسياوس_سيكام_02_تيست_بالضبط_واحد` | `colorspacious.ciecam02.test_exactly_one` | دالة |
| `كولورسباسياوس_سيكام_02_تيست_جولد` | `colorspacious.ciecam02.test_gold` | دالة |
| `كولورسباسياوس_سيكام_02_تيست_عند_نيجاتيف_A` | `colorspacious.ciecam02.test_on_negative_A` | دالة |
| `كولورسباسياوس_سيكام_02_تيست_فيكتوريزيد` | `colorspacious.ciecam02.test_vectorized` | دالة |
| `كولورسباسياوس_سيكام_02_تيست_ميسك` | `colorspacious.ciecam02.test_misc` | دالة |
| `كولورسباسياوس_سيكام_02_تيست_ينفيرس` | `colorspacious.ciecam02.test_inverse` | دالة |
| `كولورسباسياوس_سيكام_02_ريكوير_بالضبط_واحد` | `colorspacious.ciecam02.require_exactly_one` | دالة |
| `كولورسباسياوس_سيكام_02_سيكام_02_سباك` | `colorspacious.ciecam02.CIECAM02Space` | دالة |
| `كولورسباسياوس_سيكام_02_سيكام_02_سباك_سيكام02_إلى_كسيز10` | `colorspacious.ciecam02.CIECAM02Space.CIECAM02_to_XYZ100` | دالة |
| `كولورسباسياوس_سيكام_02_سيكام_02_سباك_كسيز10_إلى_سيكام02` | `colorspacious.ciecam02.CIECAM02Space.XYZ100_to_CIECAM02` | دالة |
| `كولورسباسياوس_سيكام_02_سيكام_02_سوراوند` | `colorspacious.ciecam02.CIECAM02Surround` | دالة |
| `كولورسباسياوس_سيكام_02_نيجاتيف_A_خطأ` | `colorspacious.ciecam02.NegativeAError` | دالة |
| `كولورسباسياوس_كفد_تيست_ماتشادو_يت_ال_2009_ماتريكس` | `colorspacious.cvd.test_machado_et_al_2009_matrix` | دالة |
| `كولورسباسياوس_كفد_ماتشادو_يت_ال_2009_ماتريكس` | `colorspacious.cvd.machado_et_al_2009_matrix` | دالة |
| `كولورسباسياوس_كومباريسون_تيست_فرق_E` | `colorspacious.comparison.test_deltaE` | دالة |
| `كولورسباسياوس_كومباريسون_فرق_E` | `colorspacious.comparison.deltaE` | دالة |
| `كولورسباسياوس_كونفيرسيون_تشيك_كسباك_كونفيرت` | `colorspacious.conversion.check_cspace_convert` | دالة |
| `كولورسباسياوس_كونفيرسيون_تيست_اسم_الياسيس` | `colorspacious.conversion.test_name_aliases` | دالة |
| `كولورسباسياوس_كونفيرسيون_تيست_سيكام02_سوبسيت_خطأ_تشيكينج` | `colorspacious.conversion.test_CIECAM02_subset_error_checking` | دالة |
| `كولورسباسياوس_كونفيرسيون_تيست_كسباك_كونفيرت_تريفيال` | `colorspacious.conversion.test_cspace_convert_trivial` | دالة |
| `كولورسباسياوس_كونفيرسيون_تيست_كسباك_كونفيرت_لونج_باثس` | `colorspacious.conversion.test_cspace_convert_long_paths` | دالة |
| `كولورسباسياوس_كونفيرسيون_زوج` | `colorspacious.conversion.pair` | دالة |
| `كولورسباسياوس_كونفيرسيون_كسباك_كونفيرت` | `colorspacious.conversion.cspace_convert` | دالة |
| `كولورسباسياوس_كونفيرسيون_كسباك_كونفيرتير` | `colorspacious.conversion.cspace_converter` | دالة |
| `كولورسباسياوس_كونفيرسيون_نورم_كسباك_يد` | `colorspacious.conversion.norm_cspace_id` | دالة |
| `كولورسباسياوس_لويتال_2006_تيست_ريبر` | `colorspacious.luoetal2006.test_repr` | دالة |
| `كولورسباسياوس_لويتال_2006_لو_يت_ال_2006_ونيفورم_سباك` | `colorspacious.luoetal2006.LuoEtAl2006UniformSpace` | دالة |
| `كولورسباسياوس_لويتال_2006_لو_يت_ال_2006_ونيفورم_سباك_J_مه_إلى_جباب` | `colorspacious.luoetal2006.LuoEtAl2006UniformSpace.JMh_to_Jpapbp` | دالة |
| `كولورسباسياوس_لويتال_2006_لو_يت_ال_2006_ونيفورم_سباك_جباب_إلى_J_مه` | `colorspacious.luoetal2006.LuoEtAl2006UniformSpace.Jpapbp_to_JMh` | دالة |
| `كولورسباسياوس_وتيل_تيست_ستاكلاست` | `colorspacious.util.test_stacklast` | دالة |
| `كولورسباسياوس_وتيل_تيست_كولور_بولار_2_كارت` | `colorspacious.util.test_color_polar2cart` | دالة |
| `كولورسباسياوس_وتيل_تيست_كولور_كارت_2_بولار` | `colorspacious.util.test_color_cart2polar` | دالة |
| `كولورسباسياوس_وتيل_ستاكلاست` | `colorspacious.util.stacklast` | دالة |
| `كولورسباسياوس_وتيل_كولور_بولار_2_كارت` | `colorspacious.util.color_polar2cart` | دالة |
| `كولورسباسياوس_وتيل_كولور_كارت_2_بولار` | `colorspacious.util.color_cart2polar` | دالة |
| `كولورسباسياوس_يلومينانتس_اس_كسيز10_و` | `colorspacious.illuminants.as_XYZ100_w` | دالة |
| `كولورسباسياوس_يلومينانتس_تيست_اس_كسيز10_و` | `colorspacious.illuminants.test_as_XYZ100_w` | دالة |
| `كولورسباسياوس_يلومينانتس_تيست_ستاندارد_يلومينانت_كسيز10` | `colorspacious.illuminants.test_standard_illuminant_XYZ100` | دالة |
| `كولورسباسياوس_يلومينانتس_ستاندارد_يلومينانت_كسيز10` | `colorspacious.illuminants.standard_illuminant_XYZ100` | دالة |
