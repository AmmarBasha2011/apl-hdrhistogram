# مكتبة hdrhistogram للغة APL

مكتبة hdrh للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `hdrh`.

## التثبيت

```
عمار مكتبة تحميل hdrhistogram
```

أو من داخل مشروعك:

```apl
استورد hdrh
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `hdrh`، فلازم تكون متسطبة:

```
pip install hdrhistogram
```

## الكلمات اللي بتضيفها

**121 عنصراً عربياً** (الدوال: 116، الثوابت: 5).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `هدره_سجل_هيستوجرام_سجل_ريدير` | `hdrh.log.HistogramLogReader` | دالة |
| `هدره_سجل_هيستوجرام_سجل_ريدير_أضف_التالي_ينتيرفال_هيستوجرام` | `hdrh.log.HistogramLogReader.add_next_interval_histogram` | دالة |
| `هدره_سجل_هيستوجرام_سجل_ريدير_أغلق` | `hdrh.log.HistogramLogReader.close` | دالة |
| `هدره_سجل_هيستوجرام_سجل_ريدير_جلب_التالي_ينتيرفال_هيستوجرام` | `hdrh.log.HistogramLogReader.get_next_interval_histogram` | دالة |
| `هدره_سجل_هيستوجرام_سجل_ريدير_جلب_بدء_وقت_سيك` | `hdrh.log.HistogramLogReader.get_start_time_sec` | دالة |
| `هدره_سجل_هيستوجرام_سجل_وريتير` | `hdrh.log.HistogramLogWriter` | دالة |
| `هدره_سجل_هيستوجرام_سجل_وريتير_أغلق` | `hdrh.log.HistogramLogWriter.close` | دالة |
| `هدره_سجل_هيستوجرام_سجل_وريتير_اوتبوت_أساس_وقت` | `hdrh.log.HistogramLogWriter.output_base_time` | دالة |
| `هدره_سجل_هيستوجرام_سجل_وريتير_اوتبوت_بدء_وقت` | `hdrh.log.HistogramLogWriter.output_start_time` | دالة |
| `هدره_سجل_هيستوجرام_سجل_وريتير_اوتبوت_سجل_فورمات_فيرسيون` | `hdrh.log.HistogramLogWriter.output_log_format_version` | دالة |
| `هدره_سجل_هيستوجرام_سجل_وريتير_اوتبوت_كومينت` | `hdrh.log.HistogramLogWriter.output_comment` | دالة |
| `هدره_سجل_هيستوجرام_سجل_وريتير_اوتبوت_ليجيند` | `hdrh.log.HistogramLogWriter.output_legend` | دالة |
| `هدره_سجل_هيستوجرام_سجل_وريتير_اوتبوت_ينتيرفال_هيستوجرام` | `hdrh.log.HistogramLogWriter.output_interval_histogram` | دالة |
| `هدره_فرّغ_فرّغ` | `hdrh.dump.dump` | دالة |
| `هدره_كوديك_بيلود_هيدير` | `hdrh.codec.PayloadHeader` | دالة |
| `هدره_كوديك_جلب_كلمة_حجم_ين_بايتات_فروم_كوكي` | `hdrh.codec.get_word_size_in_bytes_from_cookie` | دالة |
| `هدره_كوديك_جلب_كوكي_أساس` | `hdrh.codec.get_cookie_base` | دالة |
| `هدره_كوديك_جلب_كومبريسيون_كوكي` | `hdrh.codec.get_compression_cookie` | دالة |
| `هدره_كوديك_جلب_ينكودينج_كوكي` | `hdrh.codec.get_encoding_cookie` | دالة |
| `هدره_كوديك_فرّغ_بيلود` | `hdrh.codec.dump_payload` | دالة |
| `هدره_كوديك_هدر_بيلود` | `hdrh.codec.HdrPayload` | دالة |
| `هدره_كوديك_هدر_بيلود_جلب_كاونتس` | `hdrh.codec.HdrPayload.get_counts` | دالة |
| `هدره_كوديك_هدر_بيلود_فرّغ` | `hdrh.codec.HdrPayload.dump` | دالة |
| `هدره_كوديك_هدر_بيلود_كومبريس` | `hdrh.codec.HdrPayload.compress` | دالة |
| `هدره_كوديك_هدر_بيلود_ينيت_كاونتس` | `hdrh.codec.HdrPayload.init_counts` | دالة |
| `هدره_كوديك_هدر_طول_استثناء` | `hdrh.codec.HdrLengthException` | دالة |
| `هدره_كوديك_هدر_كوكي_استثناء` | `hdrh.codec.HdrCookieException` | دالة |
| `هدره_كوديك_هدر_هيستوجرام_سيتينجس_استثناء` | `hdrh.codec.HdrHistogramSettingsException` | دالة |
| `هدره_كوديك_هدر_هيستوجرام_ينكودير` | `hdrh.codec.HdrHistogramEncoder` | دالة |
| `هدره_كوديك_هدر_هيستوجرام_ينكودير_أضف` | `hdrh.codec.HdrHistogramEncoder.add` | دالة |
| `هدره_كوديك_هدر_هيستوجرام_ينكودير_جلب_كاونتس` | `hdrh.codec.HdrHistogramEncoder.get_counts` | دالة |
| `هدره_كوديك_هدر_هيستوجرام_ينكودير_ديكود` | `hdrh.codec.HdrHistogramEncoder.decode` | دالة |
| `هدره_كوديك_هدر_هيستوجرام_ينكودير_ينكود` | `hdrh.codec.HdrHistogramEncoder.encode` | دالة |
| `هدره_كوديك_يكستيرنال_هيدير` | `hdrh.codec.ExternalHeader` | دالة |
| `هدره_هيستوجرام_جلب_بوكيت_عدد` | `hdrh.histogram.get_bucket_count` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام` | `hdrh.histogram.HdrHistogram` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_أضف` | `hdrh.histogram.HdrHistogram.add` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_اوتبوت_بيرسينتيل_ديستريبوتيون` | `hdrh.histogram.HdrHistogram.output_percentile_distribution` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_أدنى_قيمة` | `hdrh.histogram.HdrHistogram.get_min_value` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_أقصى_قيمة` | `hdrh.histogram.HdrHistogram.get_max_value` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_إجمالي_عدد` | `hdrh.histogram.HdrHistogram.get_total_count` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_بدء_وقت_ستامب` | `hdrh.histogram.HdrHistogram.get_start_time_stamp` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_بيرسينتيل_إلى_قيمة_قاموس` | `hdrh.histogram.HdrHistogram.get_percentile_to_value_dict` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_بيرسينتيل_مكرر` | `hdrh.histogram.HdrHistogram.get_percentile_iterator` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_تاج` | `hdrh.histogram.HdrHistogram.get_tag` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_تارجيت_عدد_عند_بيرسينتيل` | `hdrh.histogram.HdrHistogram.get_target_count_at_percentile` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_ريكورديد_مكرر` | `hdrh.histogram.HdrHistogram.get_recorded_iterator` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_ستديف` | `hdrh.histogram.HdrHistogram.get_stddev` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_سجل_مكرر` | `hdrh.histogram.HdrHistogram.get_log_iterator` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_صحيح_إلى_داوبل_كونفيرسيون_راتيو` | `hdrh.histogram.HdrHistogram.get_int_to_double_conversion_ratio` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_عدد_عند_سوب_بوكيت` | `hdrh.histogram.HdrHistogram.get_count_at_sub_bucket` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_عدد_عند_فهرس` | `hdrh.histogram.HdrHistogram.get_count_at_index` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_عدد_عند_قيمة` | `hdrh.histogram.HdrHistogram.get_count_at_value` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_قيمة_عند_بيرسينتيل` | `hdrh.histogram.HdrHistogram.get_value_at_percentile` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_قيمة_فروم_سوب_بوكيت` | `hdrh.histogram.HdrHistogram.get_value_from_sub_bucket` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_قيمة_فروم_فهرس` | `hdrh.histogram.HdrHistogram.get_value_from_index` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_كاونتس_اري_فهرس` | `hdrh.histogram.HdrHistogram.get_counts_array_index` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_كل_قيم_مكرر` | `hdrh.histogram.HdrHistogram.get_all_values_iterator` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_كلمة_حجم` | `hdrh.histogram.HdrHistogram.get_word_size` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_لويست_يكويفالينت_قيمة` | `hdrh.histogram.HdrHistogram.get_lowest_equivalent_value` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_لينير_مكرر` | `hdrh.histogram.HdrHistogram.get_linear_iterator` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_متوسط_قيمة` | `hdrh.histogram.HdrHistogram.get_mean_value` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_نهاية_وقت_ستامب` | `hdrh.histogram.HdrHistogram.get_end_time_stamp` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_جلب_هيغيست_يكويفالينت_قيمة` | `hdrh.histogram.HdrHistogram.get_highest_equivalent_value` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_ديكود` | `hdrh.histogram.HdrHistogram.decode` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_ديكود_اند_أضف` | `hdrh.histogram.HdrHistogram.decode_and_add` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_ريسيت` | `hdrh.histogram.HdrHistogram.reset` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_ريكورد_قيمة` | `hdrh.histogram.HdrHistogram.record_value` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_ريكورد_كوريكتيد_قيمة` | `hdrh.histogram.HdrHistogram.record_corrected_value` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_ضبط_بدء_وقت_ستامب` | `hdrh.histogram.HdrHistogram.set_start_time_stamp` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_ضبط_تاج` | `hdrh.histogram.HdrHistogram.set_tag` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_ضبط_نهاية_وقت_ستامب` | `hdrh.histogram.HdrHistogram.set_end_time_stamp` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_ضبط_ينتيرنال_تاكينج_قيم` | `hdrh.histogram.HdrHistogram.set_internal_tacking_values` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_فرّغ` | `hdrh.histogram.HdrHistogram.dump` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_قيم_ار_يكويفالينت` | `hdrh.histogram.HdrHistogram.values_are_equivalent` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_يكوالس` | `hdrh.histogram.HdrHistogram.equals` | دالة |
| `هدره_هيستوجرام_هدر_هيستوجرام_ينكود` | `hdrh.histogram.HdrHistogram.encode` | دالة |
| `هدره_يتيراتورس_بيرسينتيل_مكرر` | `hdrh.iterators.PercentileIterator` | دالة |
| `هدره_يتيراتورس_بيرسينتيل_مكرر_جلب_بيرسينتيل_يتيراتيد_إلى` | `hdrh.iterators.PercentileIterator.get_percentile_iterated_to` | دالة |
| `هدره_يتيراتورس_بيرسينتيل_مكرر_جلب_بيرسينتيل_يتيراتيد_فروم` | `hdrh.iterators.PercentileIterator.get_percentile_iterated_from` | دالة |
| `هدره_يتيراتورس_بيرسينتيل_مكرر_ريتشيد_يتيراتيون_ليفيل` | `hdrh.iterators.PercentileIterator.reached_iteration_level` | دالة |
| `هدره_يتيراتورس_بيرسينتيل_مكرر_ريسيت` | `hdrh.iterators.PercentileIterator.reset` | دالة |
| `هدره_يتيراتورس_بيرسينتيل_مكرر_يملك_التالي` | `hdrh.iterators.PercentileIterator.has_next` | دالة |
| `هدره_يتيراتورس_بيرسينتيل_مكرر_ينكريمينت_يتيراتيون_ليفيل` | `hdrh.iterators.PercentileIterator.increment_iteration_level` | دالة |
| `هدره_يتيراتورس_ريكورديد_مكرر` | `hdrh.iterators.RecordedIterator` | دالة |
| `هدره_يتيراتورس_ريكورديد_مكرر_ريتشيد_يتيراتيون_ليفيل` | `hdrh.iterators.RecordedIterator.reached_iteration_level` | دالة |
| `هدره_يتيراتورس_سجل_مكرر` | `hdrh.iterators.LogIterator` | دالة |
| `هدره_يتيراتورس_سجل_مكرر_ريسيت` | `hdrh.iterators.LogIterator.reset` | دالة |
| `هدره_يتيراتورس_سجل_مكرر_ينكريمينت_يتيراتيون_ليفيل` | `hdrh.iterators.LogIterator.increment_iteration_level` | دالة |
| `هدره_يتيراتورس_كل_قيم_مكرر` | `hdrh.iterators.AllValuesIterator` | دالة |
| `هدره_يتيراتورس_كل_قيم_مكرر_ريتشيد_يتيراتيون_ليفيل` | `hdrh.iterators.AllValuesIterator.reached_iteration_level` | دالة |
| `هدره_يتيراتورس_كل_قيم_مكرر_ريسيت` | `hdrh.iterators.AllValuesIterator.reset` | دالة |
| `هدره_يتيراتورس_كل_قيم_مكرر_يملك_التالي` | `hdrh.iterators.AllValuesIterator.has_next` | دالة |
| `هدره_يتيراتورس_كل_قيم_مكرر_ينكريمينت_يتيراتيون_ليفيل` | `hdrh.iterators.AllValuesIterator.increment_iteration_level` | دالة |
| `هدره_يتيراتورس_لينير_مكرر` | `hdrh.iterators.LinearIterator` | دالة |
| `هدره_يتيراتورس_لينير_مكرر_ريسيت` | `hdrh.iterators.LinearIterator.reset` | دالة |
| `هدره_يتيراتورس_لينير_مكرر_ينكريمينت_يتيراتيون_ليفيل` | `hdrh.iterators.LinearIterator.increment_iteration_level` | دالة |
| `هدره_يتيراتورس_مجرد_لي_لو_يتيراتورتيب` | `hdrh.iterators.AbstractLiLoIteratortype` | دالة |
| `هدره_يتيراتورس_مجرد_لي_لو_يتيراتورتيب_جلب_قيمة_يتيراتيد_إلى` | `hdrh.iterators.AbstractLiLoIteratortype.get_value_iterated_to` | دالة |
| `هدره_يتيراتورس_مجرد_لي_لو_يتيراتورتيب_ريتشيد_يتيراتيون_ليفيل` | `hdrh.iterators.AbstractLiLoIteratortype.reached_iteration_level` | دالة |
| `هدره_يتيراتورس_مجرد_لي_لو_يتيراتورتيب_ريسيت` | `hdrh.iterators.AbstractLiLoIteratortype.reset` | دالة |
| `هدره_يتيراتورس_مجرد_لي_لو_يتيراتورتيب_يملك_التالي` | `hdrh.iterators.AbstractLiLoIteratortype.has_next` | دالة |
| `هدره_يتيراتورس_مجرد_لي_لو_يتيراتورتيب_ينكريمينت_يتيراتيون_ليفيل` | `hdrh.iterators.AbstractLiLoIteratortype.increment_iteration_level` | دالة |
| `هدره_يتيراتورس_مجرد_هدر_مكرر` | `hdrh.iterators.AbstractHdrIterator` | دالة |
| `هدره_يتيراتورس_مجرد_هدر_مكرر_التالي` | `hdrh.iterators.AbstractHdrIterator.next` | دالة |
| `هدره_يتيراتورس_مجرد_هدر_مكرر_جلب_بيرسينتيل_يتيراتيد_إلى` | `hdrh.iterators.AbstractHdrIterator.get_percentile_iterated_to` | دالة |
| `هدره_يتيراتورس_مجرد_هدر_مكرر_جلب_بيرسينتيل_يتيراتيد_فروم` | `hdrh.iterators.AbstractHdrIterator.get_percentile_iterated_from` | دالة |
| `هدره_يتيراتورس_مجرد_هدر_مكرر_جلب_قيمة_يتيراتيد_إلى` | `hdrh.iterators.AbstractHdrIterator.get_value_iterated_to` | دالة |
| `هدره_يتيراتورس_مجرد_هدر_مكرر_ريتشيد_يتيراتيون_ليفيل` | `hdrh.iterators.AbstractHdrIterator.reached_iteration_level` | دالة |
| `هدره_يتيراتورس_مجرد_هدر_مكرر_ريسيت_مكرر` | `hdrh.iterators.AbstractHdrIterator.reset_iterator` | دالة |
| `هدره_يتيراتورس_مجرد_هدر_مكرر_يملك_التالي` | `hdrh.iterators.AbstractHdrIterator.has_next` | دالة |
| `هدره_يتيراتورس_مجرد_هدر_مكرر_ينكريمينت_سوب_بوكيت` | `hdrh.iterators.AbstractHdrIterator.increment_sub_bucket` | دالة |
| `هدره_يتيراتورس_مجرد_هدر_مكرر_ينكريمينت_يتيراتيون_ليفيل` | `hdrh.iterators.AbstractHdrIterator.increment_iteration_level` | دالة |
| `هدره_يتيراتورس_هدر_كونكورينت_موديفيكاتيون_استثناء` | `hdrh.iterators.HdrConcurrentModificationException` | دالة |
| `هدره_يتيراتورس_هدر_يتيراتيون_قيمة` | `hdrh.iterators.HdrIterationValue` | دالة |
| `هدره_يتيراتورس_هدر_يتيراتيون_قيمة_ضبط` | `hdrh.iterators.HdrIterationValue.set` | دالة |
| `هدره_سجل_هيستوجرام_سجل_وريتير_هيستوجرام_LOG_فورمات_فيرسيون` | `hdrh.log.HistogramLogWriter.HISTOGRAM_LOG_FORMAT_VERSION` | ثابت |
| `هدره_كوديك_MAX_كاونتس_SIZE` | `hdrh.codec.MAX_COUNTS_SIZE` | ثابت |
| `هدره_كوديك_V2_MAX_WORD_SIZE_IN_BYTES` | `hdrh.codec.V2_MAX_WORD_SIZE_IN_BYTES` | ثابت |
| `هدره_كوديك_V2_كومبريسيون_كوكي_BASE` | `hdrh.codec.V2_COMPRESSION_COOKIE_BASE` | ثابت |
| `هدره_كوديك_V2_ينكودينج_كوكي_BASE` | `hdrh.codec.V2_ENCODING_COOKIE_BASE` | ثابت |
