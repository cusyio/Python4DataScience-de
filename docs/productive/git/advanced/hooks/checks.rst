.. SPDX-FileCopyrightText: 2023 cusy GmbH
..
.. SPDX-License-Identifier: BSD-3-Clause

prek-Checks
===========

`pre-commit-hooks <https://github.com/pre-commit/pre-commit-hooks>`_
    Das pre-commit-Framework bringt bereits eine ganze Reihe von Checks mit,
    :abbr:`u. a. (unter anderem)`:

    ``check-added-large-files``
        verhindert, dass große Dateien übertragen werden
    ``check-case-conflict``
        sucht nach Dateien, die in Dateisystemen, die Groß- und Kleinschreibung
        nicht berücksichtigen, in Konflikt geraten würden
    ``check-executables-have-shebangs``
        stellt sicher, dass (nicht-binäre) ausführbare Dateien eine
        Shebang-Zeile haben
    ``check-shebang-scripts-are-executable``
        stellt sicher, dass (nicht-binäre) Dateien mit einer Shebang-Zeile
        ausführbar sind
    ``check-merge-conflict``
        sucht nach Dateien, die Merge-Conflict-Strings enthalten
    ``check-symlinks``
        prüft auf Symlinks, die auf nichts verweisen
    ``destroyed-symlinks``
        erkennt Symlinks, die in reguläre Dateien mit dem Inhalt des Pfades, auf
        den der Symlink verweist, geändert wurden.
    ``no-commit-to-branch``
        schützt Zweige vor dem Commit

`pygrep-hooks <https://github.com/pre-commit/pygrep-hooks>`_
    stellt reguläre Ausdrücke für Python und reStructuredText bereit,
    :abbr:`u.a. (unter anderem)`:

    ``python-no-log-warn``
        such nach der veralteten :meth:`.warn`-Methode von Python-Loggern
    ``python-use-type-annotations``
        erzwingt, dass Type-Annotations anstelle von Type-Comments verwendet
        werden
    ``rst-backticks``
        erkennt die Verwendung einzelner Backticks beim Schreiben von
        reStructuredText
    ``rst-directive-colons``
        erkennt, dass reStructuredText-Direktiven nicht mit einem Doppelpunkt
        oder einem Leerzeichen vor dem Doppelpunkt enden
    ``rst-inline-touching-normal``
        erkennt, dass Inline-Code in normalem Text in reStructuredText verwendet
        wird
    ``text-unicode-replacement-char``
        verhindert Dateien, die UTF-8-Unicode-Replacement-Zeichen enthalten

.. seealso::
    * `Supported hooks <https://pre-commit.com/hooks.html>`_
    * `Sourcegraph: file:^\.pre-commit-config\.yaml$
      <https://sourcegraph.com/search?q=context:global+file:%5E.pre-commit-hooks.yaml>`_
    * `Sourcegraph: file:^\.pre-commit-hooks\.yaml$ \"types: [python]\"
      <https://sourcegraph.com/search?q=context:global+file:%5E.pre-commit-hooks.yaml%24+%22types:+%5Bpython%5D%22>`_

Python
------

`Python Code Quality Authority <https://github.com/pycqa>`_
    Codequalitätswerkzeuge (und Plugins) für die Programmiersprache Python:

    `PyCQA/isort <https://github.com/PyCQA/isort>`_
        sortiert Python-Importe
    `PyCQA/flake8 <https://github.com/PyCQA/flake8>`_
        fördert die Durchsetzung eines konsistenten Python-Stils
    `PyCQA/autoflake <https://github.com/PyCQA/autoflake>`_
        entfernt unbenutzte Importe und unbenutzte Variablen aus Python-Code
    `PyCQA/bandit <https://github.com/PyCQA/bandit>`_
        Werkzeug zum Auffinden von Sicherheitslücken in Python-Code
    `pylint-dev/pylint <https://github.com/pylint-dev/pylint>`_
        Python-Linter
    `prospector-dev/prospector <https://github.com/prospector-dev/prospector>`_
        analysiert Python-Code mit Prospector
    `PyCQA/doc8 <https://github.com/PyCQA/doc8>`_
        führt doc8 zum Linting von Dokumenten aus
    `PyCQA/docformatter <https://github.com/PyCQA/docformatter>`_
        formatiert docstrings gemäß :pep:`257`
    `PyCQA/pydocstyle <https://github.com/PyCQA/pydocstyle>`_
        statisches Analysewerkzeug zur Überprüfung der Einhaltung von
        Python-Docstring-Konventionen.

`astral-sh/ruff-pre-commit <https://github.com/astral-sh/ruff-pre-commit>`_
    pre-commit-Hook für :doc:`../../../qa/ruff`

:doc:`../../../qa/black`
    für die Formatierung von Python-Code

    ``black``
        Python-Code-Formattierer
    ``black-jupyter``
        Python-Code-Formattierer für Jupyter-Notebooks

`asottile/reorder-python-imports <https://github.com/asottile/reorder-python-imports>`_
    ordnet Importe in Python-Dateien neu an
`pre-commit/mirrors-autopep8 <https://github.com/pre-commit/mirrors-autopep8>`_
    stellt `autopep8 <https://github.com/hhatto/autopep8>`__ für prek bereit
`pre-commit/mirrors-mypy <https://github.com/pre-commit/mirrors-mypy>`_
    stellt `mypy <https://github.com/python/mypy>`__ bereit
`scientific-python/cookie <https://github.com/scientific-python/cookie>`_
    evaluiert bestehende Repos anhand der `Scientific Python-Richtlinien
    <https://learn.scientific-python.org/development/>`_.
`pypa/pip-tools <https://github.com/pypa/pip-tools>`_
    kompiliert automatisch Anforderungen
`asottile/pyupgrade <https://github.com/asottile/pyupgrade>`_
    aktualisiert automatisch die Syntax für neuere Versionen
`asottile/dead <https://github.com/asottile/dead>`_
    erkkent toten Python-Code
`Lucas-C/pre-commit-hooks-safety <https://github.com/Lucas-C/pre-commit-hooks-safety>`_
    analysiert Python-Requirements auf bekannte Sicherheitsschwachstellen

.. _nbqa:

Jupyter Notebooks
-----------------

`nbQA <https://github.com/nbQA-dev/nbQA>`__
    führt :doc:`../../../qa/isort`, pyupgrade, :doc:`../../../qa/mypy`, pylint,
    :doc:`../../../qa/flake8` und mehr auf Jupyter Notebooks aus:

    ``nbqa``
        führt jedes Standard-Python-Codequalitätswerkzeug auf einem
        Jupyter-Notebook aus
    ``nbqa-black``
        führt :doc:`../../../qa/black` auf einem Jupyter-Notebook aus
    ``nbqa-check-ast``
        führt ``check-ast`` auf einem Jupyter-Notebook aus
    ``nbqa-flake8``
        führt :doc:`../../../qa/flake8` auf einem Jupyter-Notebook aus
    ``nbqa-isort``
        führt :doc:`../../../qa/isort` auf einem Jupyter-Notebook aus
    ``nbqa-mypy``
        führt :doc:`../../../qa/mypy` auf einem Jupyter-Notebook aus
    ``nbqa-pylint``
        führt ``pylint`` auf einem Jupyter-Notebook aus
    ``nbqa-pyupgrade``
        führt ``ppyupgrade`` auf einem Jupyter-Notebook aus
    ``nbqa-yapf``
        führt ``yapf`` auf einem Jupyter-Notebook aus
    ``nbqa-autopep8``
        führt ``autopep8`` auf einem Jupyter-Notebook aus
    ``nbqa-pydocstyle``
        führt ``pydocstyle`` auf einem Jupyter-Notebook aus
    ``nbqa-ruff``
        führt :doc:`../../../qa/ruff` auf einem Jupyter-Notebook aus

`nbstripout <https://github.com/kynan/nbstripout>`_
    entfernt die Ausgabe von Jupyter Notebooks

Shell-Skripte
-------------

`shellcheck-py/shellcheck-py <https://github.com/shellcheck-py/shellcheck-py>`_
    Python-Wrapper, der eine `shellcheck
    <https://shellcheck.net/>`_-Binärdatei bereitstellt
`openstack/bashate <https://opendev.org/openstack/bashate>`_
    Tool zur Durchsetzung von Codierungsrichtlinien für Bash-Programme

C, C++
------

`pre-commit/mirrors-clang-format <https://github.com/pre-commit/mirrors-clang-format>`_
    ist ein automatischer Code-Formatter aus dem
    `LLVM-/Clang <https://clang.llvm.org/docs/ClangFormat.html>`_-Projekt

Web
---

`pre-commit/mirrors-csslint <https://github.com/pre-commit/mirrors-csslint>`_
    stellt `csslint <https://github.com/CSSLint/csslint>`__ bereit
`pre-commit/mirrors-scss-lint <https://github.com/pre-commit/mirrors-scss-lint>`_
    stellt `scss-lint <https://github.com/sds/scss-lint>`__ bereit
`pre-commit/mirrors-eslint <https://github.com/pre-commit/mirrors-eslint>`_
    stellt `eslint <https://github.com/eslint/eslint>`__ bereit
`pre-commit/mirrors-fixmyjs <https://github.com/pre-commit/mirrors-fixmyjs>`_
    stellt `fixmyjs <https://github.com/jshint/fixmyjs>`__ bereit
`pre-commit/mirrors-prettier <https://github.com/pre-commit/mirrors-prettier>`_
    stellt `prettier <https://github.com/prettier/prettier>`__ bereit
`standard/standard <https://github.com/standard/standard>`_
    JavaScript-Styleguide, Linter und Formatierer

Konfigurationsdateien
---------------------

`pyproject-fmt <https://github.com/tox-dev/pyproject-fmt>`_
    formattiert :file:`pyproject.toml`-Dateien
`validate-pyproject <https://github.com/abravalheri/validate-pyproject>`_
    überprüft :file:`pyproject.toml`-Dateien
`python-jsonschema/check-jsonschema <https://github.com/python-jsonschema/check-jsonschema>`_
    für die JSON-Schema-Validierung mit Pre-Commit-Hooks und
    :ref:`github-actions`-Workflows
`rhysd/actionlint <https://github.com/rhysd/actionlint>`_
    ist ein statischer Checker für :ref:`github-actions`-Workflow-Dateien
`google/yamlfmt <https://github.com/google/yamlfmt>`_
    ist ein erweiterbares Befehlszeilen-Tool und eine Bibliothek zum Formatieren
    von :doc:`/data-processing/serialisation-formats/yaml/index`-Dateien
`adrienverge/yamllint <https://github.com/adrienverge/yamllint>`_
    überprüft nicht nur die syntaktische Korrektheit, sondern auch
    Unregelmäßigkeiten wie die Wiederholung von Schlüsseln und formale Probleme
    wie Zeilenlänge, führende Leerzeichen, Einrückungen :abbr:`usw (und so
    weiter)`.

Text, Dokumentation und Prosa
-----------------------------

`adamchainz/blacken-docs <https://github.com/adamchainz/blacken-docs>`_
    wendet :doc:`../../../qa/black` auf Python-Codeblöcke in
    Dokumentationsdateien an
`crate-ci/typos <https://github.com/crate-ci/typos>`_
    findet und korrigiert Rechtschreibfehler im Quellcode
`amperser/proselint <https://codeberg.org/amperser/proselint>`_
    ein Linter für englische Prosa
`codespell-project/codespell <https://github.com/codespell-project/codespell>`_
    überprüft Code auf häufige Rechtschreibfehler

Commit-Nachrichten
------------------

`jorisroovers/gitlint <https://github.com/jorisroovers/gitlint>`_
    überprüft eure Commit-Meldungen auf die Einhaltung stilistischer Vorgaben.
`commitizen-tools/commitizen <https://github.com/commitizen-tools/commitizen>`_
    erstellt Commit-Regeln für Projekte – automatische Versionserhöhung  und
    Erstellung des Changelogs

.. _preck-sec:

Secret-Scanning und Security
----------------------------

`sirwart/ripsecrets <https://github.com/sirwart/ripsecrets>`_
    verhindert, dass geheime Schlüssel in euren Quellcode aufgenommen werden
`Yelp/detect-secrets <https://github.com/Yelp/detect-secrets>`_
    erkennt Zeichenfolgen mit hoher Entropie, bei denen es sich wahrscheinlich
    um Passwörter handelt
`trufflesecurity/trufflehog <https://github.com/trufflesecurity/trufflehog>`_
    findet, überprüft und analysiert durchgesickerte Anmeldedaten
`gitleaks/gitleaks <https://github.com/gitleaks/gitleaks>`_
    erkennt vertrauliche Daten wie Passwörter, API-Schlüssel und Tokens in
    Git-Repos, Dateien und allem, was über ``stdin`` verfügbar ist.
`thoughtworks/talisman <https://github.com/thoughtworks/talisman>`_
    zum Erkennen und Verhindern, dass vertrauliche Informationen eingecheckt
    werden

Lizenzen
--------

`fsfe/reuse-tool <https://codeberg.org/fsfe/reuse-tool>`_
    ist ein Tool zur Einhaltung der `REUSE
    <https://reuse.software>`_-Empfehlungen
`kontrolilo <https://github.com/kontrolilo/kontrolilo>`_
    Werkzeug zur Kontrolle der Lizenzen für OSS-Abhängigkeiten
