این تابع یک پارامتر بعنوان ورودی دریافت می کند و بر اساس آن اطلاعات مربوطه را چاپ می کند

##کاربرد
از این تابع در حلقه پست ها استفاده کنید
<br/>
`<?php echo imdbi($meta_name); ?>`

##پارامتر ها
**$meta_name**
رشته - الزامی - نام فیلد مربوط به متاباکس افزونه

## نام فیلد ها
* imdbid - شناسه ای ام دی بی
* title - عنوان
* year - سال تولید
* type - نوع
* trailer - تریلر
* budget - بودجه
* gross - سودخالص
* imdbvotes - تعداد آرا
* imdbrating - رتبه از ده
* metascore - رتبه از دیدگاه منتقدین
* actors - بازیگران
* writer - نویسنده
* director - کارگردان
* runtime - مدت زمان
* released - تاریخ انتشار به میلادی
* rated - رده سنی
* plot - خلاصه داستان به انگلیسی
* awards - جوایز
* language - زبان
* country - کشور
* genre - موضوع
* poster - پوستر

##مثال ها
`<?php echo imdbi('title'); ?>`
