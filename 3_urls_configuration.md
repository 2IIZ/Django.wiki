### in yourapp/urls.py
    urlpatterns = [
        path('', views.home, name="home"),
    ]

### in yourapp/views.py

    def home(request):
        return HttpResponse("Hello World !")



### in rootproject/urls.py
    urlpatterns = [
        path('admin/', admin.site.urls),
        path('', include('yourapp.urls')),
    ]
