import simplejson as json
import urllib2

#data_file = open("meteo.json")
data = json.load(urllib2.urlopen("http://api-ratp.pierre-grimaud.fr/v2/traffic/metros"),"latin-1")

#http://api-ratp.pierre-grimaud.fr/v2/traffic/metros
#Pour la ligne 3 du RER
print data["response"]["metros"][2]["slug"]