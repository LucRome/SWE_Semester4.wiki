* **see:**
    * [django tutorial pt. 3](https://docs.djangoproject.com/en/3.1/intro/tutorial03/)
# Combining Backend Data with Frontend HTML-Visualisation:
* **use Views:**
    * functions in views.py
    * can be passed additional parameters
        * need to be included in the urls
        * e.g.: 
            * URL-Configuration:
                ```
                urlpatterns = [
                    path('<int:question_id>/', views.detail, name='detail')
                ]
                ```
            * View: (no template yet)
                ```
                def detail(request, question_id):
                    return HttpResponse("You're looking at question %s." % question_id)
                ```
* **Combining Views with Templates:**
    * *Views only need to return an HttpResponse Object, what they do doesn't matter*
    * Template: (path: polls/templates/polls/index.html) (templates/../xx.html > templates/xx.html)
        ```
        {% if latest_question_list %}
            <ul>
                {% for question in latest_question_list %}
                    <li><a href="/polls/{{ question.id }}/">{{ question.question_text }}</a></li>
                {% endfor %}
            </ul>
        {% else %}
            <p>No polls are available.</p>
        {% endif %}
        ```
    * render Template with view: (render() > HttpResponse())
        ```
        def index(request):
            latest_question_list = Question.objects.order_by('-pub_date')[:5]
            context = {'latest_question_list': latest_question_list}
            return render(request, 'polls/index.html', context)
        ```
        * context: mapps variables of template to python objects

* **do's and dont's in the Tutorial**
