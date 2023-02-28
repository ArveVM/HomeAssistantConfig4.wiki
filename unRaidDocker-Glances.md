# Glances unRaid Docker

## Why?
Get performance data from unRaid server to HA
Enable web-overview of performance/metrics

## How?
<img width="794" alt="image" src="https://user-images.githubusercontent.com/96014323/221975564-8fe86d2e-348a-4d0d-837b-a19919ebf239.png">

Integrated in HA through the Glances-integration; https://www.home-assistant.io/integrations/glances

### Setup
<img width="447" alt="image" src="https://user-images.githubusercontent.com/96014323/221976236-adc50e03-dcae-435b-96d7-667acd992204.png">




# Buggsy 2023-02-28:



issue now,,, not starting web-gui, and not providing data to HA (since 18 hours ago,, might be upgrade to 2023.2.5 - but how can that break a docker??)


http://192.168.2.141:61208/

<img width="203" alt="image" src="https://user-images.githubusercontent.com/96014323/221976568-e5dfd767-71c6-42eb-8141-c4100ef704f8.png">


feil-logg:

```
Traceback (most recent call last):
  File "/usr/local/lib/python3.9/site-packages/docker/api/client.py", line 268, in _raise_for_status
    response.raise_for_status()
  File "/usr/local/lib/python3.9/site-packages/requests/models.py", line 943, in raise_for_status
    raise HTTPError(http_error_msg, response=self)
requests.exceptions.HTTPError: 404 Client Error: Not Found for url: http+docker://localhost/v1.41/images/f13412c6b5ecc77ad4185ef40583480747a656004b6e086b34a7081aea5d28b5/json

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "/usr/local/lib/python3.9/runpy.py", line 197, in _run_module_as_main
    return _run_code(code, main_globals, None,
  File "/usr/local/lib/python3.9/runpy.py", line 87, in _run_code
    exec(code, run_globals)
  File "/usr/local/lib/python3.9/site-packages/glances/__main__.py", line 29, in <module>
    glances.main()
  File "/usr/local/lib/python3.9/site-packages/glances/__init__.py", line 149, in main
    start(config=core.get_config(), args= core.get_args())
  File "/usr/local/lib/python3.9/site-packages/glances/__init__.py", line 109, in start
    mode = GlancesMode(config=config, args=args)
  File "/usr/local/lib/python3.9/site-packages/glances/webserver.py", line 41, in __init__
    self.stats.update()
  File "/usr/local/lib/python3.9/site-packages/glances/stats.py", line 230, in update
    self._plugins[p].update()
  File "/usr/local/lib/python3.9/site-packages/glances/plugins/glances_plugin.py", line 1047, in wrapper
    ret = fct(self, *args, **kw)
  File "/usr/local/lib/python3.9/site-packages/glances/plugins/glances_plugin.py", line 1062, in wrapper
    ret = fct(*args, **kw)
  File "/usr/local/lib/python3.9/site-packages/glances/plugins/glances_docker.py", line 250, in update
    container_stats['Image'] = container.image.tags
  File "/usr/local/lib/python3.9/site-packages/docker/models/containers.py", line 40, in image
    return self.client.images.get(image_id.split(':')[1])
  File "/usr/local/lib/python3.9/site-packages/docker/models/images.py", line 316, in get
    return self.prepare_model(self.client.api.inspect_image(name))
  File "/usr/local/lib/python3.9/site-packages/docker/utils/decorators.py", line 19, in wrapped
    return f(self, resource_id, *args, **kwargs)
  File "/usr/local/lib/python3.9/site-packages/docker/api/image.py", line 253, in inspect_image
    return self._result(
  File "/usr/local/lib/python3.9/site-packages/docker/api/client.py", line 274, in _result
    self._raise_for_status(response)
  File "/usr/local/lib/python3.9/site-packages/docker/api/client.py", line 270, in _raise_for_status
    raise create_api_error_from_http_exception(e)
  File "/usr/local/lib/python3.9/site-packages/docker/errors.py", line 31, in create_api_error_from_http_exception
    raise cls(e, response=response, explanation=explanation)
docker.errors.ImageNotFound: 404 Client Error for http+docker://localhost/v1.41/images/f13412c6b5ecc77ad4185ef40583480747a656004b6e086b34a7081aea5d28b5/json: Not Found ("no such image: f13412c6b5ecc77ad4185ef40583480747a656004b6e086b34a7081aea5d28b5: No such image: sha256:f13412c6b5ecc77ad4185ef40583480747a656004b6e086b34a7081aea5d28b5")
```