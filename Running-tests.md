There are some quick and dirty tests under the coldsweat/tests dir. 

{{{
python -m coldsweat.tests.opml
python -m coldsweat.tests.discovery
python -m coldsweat.tests.processor
python -m coldsweat.tests.strip
python -m coldsweat.tests.scrub
python -m coldsweat.tests.fetcher
}}}

Note that Fever API tests require an endpoint URL. For example:
{{{
python -m coldsweat.tests.fever http://localhost:8080/fever
}}}

