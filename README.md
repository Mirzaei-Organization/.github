# .github
نام‌گذاری Branchها را استاندارد می‌کنیم:
نوع Branch	کاربرد	مثال
main	نسخه پایدار	main
feature	قابلیت جدید	feature/user-login
bugfix	رفع اشکال	bugfix/login-error
hotfix	رفع خطای فوری	hotfix/payment-error
release	آماده‌سازی انتشار	release/1.0.0

قانون تیم:
- هیچ برنامه‌نویسی مستقیماً روی main کار نکند.
- هر قابلیت جدید Branch مستقل داشته باشد.
- پس از تکمیل کار، Pull Request ایجاد شود.
- بعد از بررسی و تأیید، Merge انجام شود.
