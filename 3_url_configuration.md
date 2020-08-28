Create a urls.py in your app.

in views.py
`
def news(request):\n
    return HttpResponse("<h1>This is the first New</h1>")
`