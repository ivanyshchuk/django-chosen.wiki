Welcome to the django-chosen wiki!

from chosen.chosen import ChosenChoiceField, ChosenModelChoiceField

twst = ChosenChoiceField(label=_(u'test'), overlay=_(u'test_'), choices=(('', '-------------'),))

test_1 = ChosenModelChoiceField(label=_(u'test'), bool_field='is_active', group_by_field='is_active', queryset=Model.objects.using(db).all().order_by('description'))