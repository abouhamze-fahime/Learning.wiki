# **Managed Code**

In simple terms the code which is executed by CLR (Common Language Runtime) is called Managed Code, any application which is developed in .Net framework is going to work under CLR, the CLR internally uses the Garbage Collector to clear the unused memory and also used the other functionalities like CTS, CAS etc.
<div dir="rtl">
این کدها توسط CLR(Common Language Runtime)  اجرا می شوند هر برنامه ای که در چهارچوب .Net توسعه یافته باشد تحت CLR کار میکند و CLR به صورت داخلی از Garbage collector برای پاک کردن حافظه استفاده نشده وهمچنین از سایر عملکردها مانند CTS، CAS و غیره استفاده می کند.
</div>

# **Unmanaged Code**

The unmanaged code is basically developed using other languages (other than .Net Framework), so it uses its own language runtime to execute the applications. The application runtime will take care of its memory management, security etc...

Even if we do not install .Net framework the unmanaged code will work properly as it is not depending on the CLR.
If we need to execute the Managed code application we must need to install .Net frame work as we need CLR to execute this code.
<div dir="rtl">
این کدها با استفاده از زبانهای دیگر غیر از .Net Framework برای توسعه استفاده میکند. زمان اجرا از مدیریت حافظه و امنیت مراقبت میکند.به CLR وابسته نیست.  
</div>