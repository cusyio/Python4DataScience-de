.. SPDX-FileCopyrightText: 2026 cusy GmbH
..
.. SPDX-License-Identifier: BSD-3-Clause

CodSpeed
========

`CodSpeed <https://codspeed.io>`_ für Performance-:term:`Regressionstests
<Regressionstest>` zeigt euch differentierende `Flame-Graphs
<https://www.brendangregg.com/flamegraphs.html>`_ an, mit denen ihr genau
bestimmen könnt, was langsamer wurde, Commit für Commit. CodeSpeed läuft
zusammen mit :doc:`python-basics:test/libs/pytest/index` und
:doc:`python-basics:test/libs/tox` auf jedem Rechner, aber auch in GitHub Actions,
:doc:`GitLab CI </productive/git/advanced/gitlab/ci-cd/index>` und weiteren
Diensten.

Installation
------------

`pytest-codspeed <https://github.com/CodSpeedHQ/pytest-codspeed>`_ ist ein
:doc:`python-basics:test/libs/pytest/index`-Plugin, das sich einfach mit
:term:`uv` installieren lässt:

.. code-block:: console

   $ uv add --group benchmark pytest-codspeed

Verwendung
----------

Anschließend könnt ihr CodSpeed in euren Tests verwenden mit dem
`@pytest.mark.benchmark`-:doc:`Dekorator <python-basics:functions/decorators>`,
:abbr:`z.B. (zum Beispiel)`:

.. code-block:: python
   :caption: test_bench_squares.py

   import pytest


   @pytest.mark.benchmark
   @pytest.mark.parametrize("size", [int(1e5), int(1e6), int(1e7), int(1e8)])
   def test_parametrized_benchmark(benchmark, size):
       data = list(range(6))
       sqrs = sum(i**2 for i in data)

Da hierbei jedoch die gesamte Funktion gemessen wird, empfiehlt sich, die
Benchmark-:doc:`Fixture <python-basics:test/libs/pytest/fixtures>` ``benchmark``
zu verwenden, um genau auszusteuern, welcher Code gemessen wird:

.. code-block:: python
   :caption: test_bench_squares.py

   @pytest.mark.parametrize("size", [int(1e5), int(1e6), int(1e7), int(1e8)])
   def test_mean_performance(benchmark):
       data = list(range(6))
       sqrs = benchmark(lambda: sum(i**2 for i in data))

.. seealso::
   * `pytest-codspeed documentation
     <https://codspeed.io/docs/reference/pytest-codspeed>`_

Benchmarks lokal ausführen
--------------------------

Wenn ihr die Benchmark-Tests lokal ausführen möchtet, könnt ihr das
pytest-Flag ``--codspeed`` verwenden:

.. code-block:: pytest

   $ uv run pytest tests/ --codspeed
   ============================= test session starts =============================
   platform darwin -- Python 3.14.6, pytest-9.1.1, pluggy-1.6.0
   codspeed: 5.0.3 (enabled, mode: walltime, callgraph: not supported, timer_resolution: 41.7ns)
   rootdir: /Users/veit/sandbox/codspeed-example
   configfile: pyproject.toml
   plugins: xdist-3.8.0, codspeed-5.0.3
   collected 4 items

   tests/test_bench_squares.py ....                                        [100%]

                                  Benchmark Results
   ┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━┳━━━━━━━━┳━━━━━━━━━┳━━━━━━━┓
   ┃                                        ┃    Time ┃   Rel. ┃     Run ┃       ┃
   ┃                              Benchmark ┃  (best) ┃ StdDev ┃    time ┃ Iters ┃
   ┡━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━╇━━━━━━━━╇━━━━━━━━━╇━━━━━━━┩
   │    test_parametrized_benchmark[100000] │ 221.26… │   1.6% │   2.99s │   938 │
   │   test_parametrized_benchmark[1000000] │  16.6ms │   2.4% │   3.00s │    88 │
   │  test_parametrized_benchmark[10000000] │ 407.8ms │   0.4% │   2.87s │     7 │
   │ test_parametrized_benchmark[100000000] │   4.39s │   0.0% │   4.39s │     1 │
   └────────────────────────────────────────┴─────────┴────────┴─────────┴───────┘

   ================================ 4 benchmarked ================================

   ============================= 4 passed in 27.99s ==============================

Kommandozeilenoptionen
----------------------

:samp:`--codspeed`
    aktiviert das :doc:`pytest-Plugin <python-basics:test/libs/pytest/plugins>`
    ``pytest-codspeed`` für die Testsitzung.
:samp:`--codspeed-mode [auto|simulation|walltime|memory]`
    Der Standardwert ist ``auto``.

    ``auto``
        wählt das Messinstrument automatisch entsprechend der Umgebung aus
    ``simulation``
        wählt das `CPU Simulation Instrument
        <https://codspeed.io/docs/instruments/cpu>`_

    .. _walltime:

    ``walltime``
        wählt das `Walltime Instrument
        <https://codspeed.io/docs/instruments/walltime>`_, das automatisch
        aus den Profiling-Daten für jeden Benchmark `Flame-Graphs
        <https://www.brendangregg.com/flamegraphs.html>`_ erstellt.

        :samp:`--codspeed-warmup-time {[NUMBER]}`
            Der Standardwert ist ``0``.

            Die Zeit zum Aufwärmen in Sekunden.

        :samp:`--codspeed-max-time {[NUMBER]}`
            Der Standardwert ist ``1``.

            Die maximale Dauer für die Ausführung in Sekunden.

        :samp:`--codspeed-max-rounds {[NUMBER]}`
            Der Standardwert ist ``100``.

            Die maximale Anzahl an Durchläufen.

    ``memory``
        wählt das `Memory Instrument
        <https://codspeed.io/docs/instruments/memory>`_

Benchmarks mit tox ausführen
----------------------------

Ihr könnt Codspeed auch mit :doc:`python-basics:test/libs/tox` verwenden. Hierfür
könnt ihr tox :abbr:`z. B. (zum Beispiel)` in der :ref:`pyroject.toml
<pyproject-toml>`-Datei so konfigurieren:

.. code-block:: toml
   :caption: pyproject.toml

   [dependency-groups]
   benchmark = [
     { include-group = "tests" },
     "pytest-codspeed",
     "pytest-xdist[psutil]",
   ]

   [tool.tox]
   env_list = ["codspeed"]

   [tool.tox.env.codspeed]
   dependency_groups = "benchmark"
   commands = "pytest -n auto --codspeed bench"

Ausführen der Benchmarks in eurer :term:`CI`
--------------------------------------------

GitHub Action
~~~~~~~~~~~~~

In GitHub könnt ihr die Aktion ``CodSpeedHQ/action`` verwenden, um die
Benchmarks auszuführen:

.. literalinclude:: codspeed.yml
   :caption: .github/workflows/codspeed.yml
   :language: yaml

GitLab CI
~~~~~~~~~

In GitLab könnt ihr in der :file:`.gitlab-ci.yml` folgendes konfigurieren:

.. code-block:: yaml
   :caption: .gitlab-ci.yml

   variables:
     UV_VERSION: 0.14
     PYTHON_VERSION: 3.15
     BASE_LAYER: trixie-slim

   workflow:
     rules:
       - if: $CI_PIPELINE_SOURCE == 'merge_request_event'
       - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

   codspeed:
     stage: codspeed
     image: ghcr.io/astral-sh/uv:$UV_VERSION-python$PYTHON_VERSION-$BASE_LAYER
     variables:
       UV_CACHE_DIR: .uv-cache
     cache:
       - key:
           files:
             - uv.lock
         paths:
           - $UV_CACHE_DIR
     before_script:
       - uv sync --group benchmark
       - curl -fsSL https://codspeed.io/install.sh | sh -s -- --quiet
     script:
       - codspeed run --mode simulation -- pytest tests/ --codspeed
     after_script:
       - uv cache prune --ci
