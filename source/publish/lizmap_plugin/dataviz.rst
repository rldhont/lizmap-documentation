.. include:: ../../substitutions.rst

Dataviz — Display some charts
=============================

.. contents::
   :depth: 3

Principle
---------

With the dataviz panel, you can create a few kinds of graph with only a few clicks:

- scatter
- pie
- histogram
- box
- bar
- histogram2d
- polar
- sunburst
- HTML

.. image:: /images/publish-01-dataviz-interface.jpg
   :align: center
   :scale: 80%

Prerequisites
-------------

.. include:: ../../shared/wfs_layer.rst

Video tutorial
--------------

This `video <https://www.youtube.com/embed/aGJnScdkEtE>`_ is an quick start how to setup a filtered chart in a parent popup.

.. raw:: html

    <p align="center"><iframe width="560" height="315" src="https://www.youtube.com/embed/aGJnScdkEtE" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe></p>

Configuring the tool
--------------------

.. tip::
    You can start using the plugin ``DataPlotly`` to create your graph in QGIS itself.
    So you can have a preview about what is possible *more or less* about dataviz with your layers.
    But keep in mind that Lizmap and DataPlotLy, even if's using the same dataviz engine
    (`plotly <https://plotly.com/>`_), features are different between these two tools.

You can easily configure it with the plugin Lizmap in QGIS in the :guilabel:`Dataviz` panel.

At the layer level
^^^^^^^^^^^^^^^^^^

.. image:: /images/interface-publisher-dataviz.jpg
    :align: center
    :scale: 80%

- To enable a layer with dataviz capabilities:

    1. .. include:: ../../shared/add_layer.rst
    2. Select the type of chart to add. According to your choices, the form will adapt it self. Read below the kind of charts.
    3. **Title** : Here you can write the title you want for your chart.
    4. **Description** : The description of the chart. You can include HTML.
    5. *Select the layer* in the drop-down list.
    6. **X field** : The X field of your graph. It might be empty for a few types.
    7. **Aggregation** : For a few types of charts like bar or pie, you can chose to aggregate the data in
        the graph. There are a few aggregate functions available - average(avg), sum, count, median, stddev, min, max, first, last.
        Since Lizmap Web Client 3.11, each trace can have its own aggregation, see :ref:`dataviz-traces`.
    8. **Traces** : Depending of the kind of chart, you can add one or many traces : the Y field of your graph.
        Each trace has its own options, see :ref:`dataviz-traces` below.
    9. Depending of the kind of chart, there is now different options.
    10. **Layout** : The layout can be customized. It must be a JSON dictionary.
        You can read the `documentation of Plotly <https://plotly.com/javascript/reference/layout/>`_ about the layout configuration
    11. **Display filtered plot in popups of parent layer** : if you check this checkbox, the children of your
        layer will get the same graph as the parent plot but filtered only for them.
        It's useful if you want to see the statistics of one entity instead of all.
    12. **Only show child popup** : The main graph will not be shown in the main container and only the filtered
        graph of the relation of the layer will be displayed in the popup when you select the element.
    13. **Display the legend**, sometimes, the legend is not necessary.
    14. **Display plot only when the layer is visible**.
    15. Some options might be visible or not according to the kind of chart, like choosing for horizontal/vertical
        layout for a bar chart.

- .. include:: ../../shared/edit_layer.rst
- .. include:: ../../shared/remove_layer.rst
- .. include:: ../../shared/move_up_down_layer.rst
- .. include:: ../../shared/field_alias.rst


.. _dataviz-traces:

Traces
^^^^^^

A trace is a series of values in the chart, read from the **Y field**. The table of traces shows the options of each
trace, and a trace is edited in its own window.

.. image:: /images/dataviz-traces-table.png
   :align: center

.. image:: /images/dataviz-trace-dialog.png
   :align: center

Since Lizmap Web Client 3.11, these options are available for each trace. With an older version of Lizmap Web Client,
the plugin highlights them, and they are not used.

* **Name** : the name of the trace, displayed in the legend and when hovering the chart. If it is empty, the alias of
  the Y field is used, or its name.
* **Trace type** : for a **bar** or a **scatter** chart, each trace can be drawn as bars or as a line, to mix both
  in the same chart. By default, the trace has the type of the chart.
* **Aggregation** : the aggregate function of the trace, instead of the one of the chart. For instance, the average of
  the temperatures and the sum of the rain, by day.
* **Axis** : for a **bar** or a **scatter** chart, the trace can be displayed on the primary axis, on the left, or on
  a secondary axis, on the right (at the top for a horizontal bar chart). It is useful for values having another unit
  or another order of magnitude than the other traces.
* **Reversed axis** : for a **bar** or a **scatter** chart, the values of the axis of the trace increase downwards.
  For instance, bars of rain hang from the top of the chart, above a line of temperatures.
* **Unit** : the unit of the values, for instance ``mm`` or ``°C``. It is displayed when hovering the chart, in the
  legend and in the title of the axis. It is available for the **bar**, **scatter**, **pie**, **polar** and
  **sunburst** charts.
* **Color**, **Color field** and **Z field** (for a sunburst chart) are the same as before.

.. tip::
    In the window of a trace, the plugin suggests the secondary axis when the values of the trace have another order
    of magnitude than the other traces on the primary axis, for instance a flow in m³/s and some rain in mm.
    The values are estimated quickly, from a sample of the features for a sum.

    .. image:: /images/dataviz-trace-axis-suggestion.png
       :align: center

When the chart has several traces, hovering it displays the values of all the traces for the same X value, even
a line hidden behind a bar. When an axis has a single trace, its title has the color of the trace.

Example: rain and temperatures


With a layer of daily weather measures, having the fields ``day``, ``temperature`` and ``rain``:

1. Add a **bar** chart, with ``day`` as the **X field**.
2. Add a trace for ``temperature``, named ``Temperature``, with the **Scatter** type, the **Average** aggregation,
   on the **Primary** axis, with the unit ``°C``.
3. Add a trace for ``rain``, named ``Rain``, with the **Bar** type, the **Sum** aggregation, on the **Secondary**
   axis, reversed, with the unit ``mm``.

.. image:: /images/dataviz-combined-traces.png
   :align: center

At the project level
^^^^^^^^^^^^^^^^^^^^

..  image:: /images/interface-dataviz.jpg
   :align: center

1. You have the possibility to change the value to **dock**, **bottomdock** or **right-dock** these options change
where your dataviz panel will be located in your Lizmap's project. You have 3 positions available, at the
right of the screen, bottom and right.

2. You have the possibility to write in HTML the layout of the container of your charts. If you are proficient
in the HTML language, there are a lot of possibilities and you can customize your container the way you want.

For instance, this bootstrap HTML code will produce the layout below:

.. code-block:: html

    <div class="container-fluid">
        <div class="row">
            <div class="col-6">$0</div>
            <div class="col-6">$1</div>
        </div>
        <div class="row">
            <div class="col-12">$2</div>
        </div>
    </div>

.. note::
    Since Lizmap 3.10, the interface uses Bootstrap 5. The Bootstrap 2 classes ``row-fluid`` and ``span*`` must be
    replaced by ``row`` and ``col-*``.


.. image:: /images/publish-03-dataviz-html-example.jpg
   :align: center
   :scale: 80%

JSON layout
^^^^^^^^^^^

The layout option, allows you to configure many options by writing up a JSON object.
See the full reference on the `Plotly documentation <https://plotly.com/javascript/reference/layout/>`_.

The following examples show how to use some properties depending of the layout property:

* Add units in the Y (vertical) axis numbers:

.. code-block:: javascript

    // Add " ha" suffix
    {"yaxis": {"ticksuffix": " ha"}}


* Remove labels in the X (horizontal) axis:

.. code-block:: javascript

    // Hode X labels. Use yaxis for Y labels
    {"xaxis": {"showticklabels": false}}


* Remove the automatic `k`, `M` or `G` suffix (ex: `10 M`) for big number in the axis and in the hover tooltip:

.. code-block:: javascript

    {"yaxis": {"tickformat": ",.2f"}}

* Order of the bars for a bar chart. Use ascending or descending values:

.. code-block:: javascript

    // By ascending X value
    {"xaxis": {"categoryorder": "category ascending"}}

    // By descending bar height (total Y value)
    {"xaxis": {"categoryorder": "total ascending"}}


* Set margins. Use `l` for left, `t` for top, `r` for right and `b` for bottom:

.. code-block:: javascript

    // Shift the plot to the right (to display big Y axis labels)
    {"margin": {"l": 70}}


* Define font properties:

.. code-block:: javascript

    // Change X axis font size
    {"xaxis": {"tickfont": {"size": 10}}}


* Change the legend position

.. code-block:: javascript

    // Move the legend at the right outside the plot
    {"legend": {"x": 1, "y": 0}}


* You can combine any of the properties, for example:

.. code-block:: javascript

    {
        "xaxis": {
            "categoryorder": "total ascending"
            "tickfont": {
                "size": 10
            }
        },
        "yaxis": {
            "showticklabels": false
        }
    }

Other customisation with JavaScript scripts
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

We can also modify charts with some JavaScript scripts.

* You can decide to not have any number after the comma for the first chart (ID ``dataviz_plot_0``), for example:

.. code-block:: javascript

    lizMap.events.on({
        'datavizplotloaded': (evt) => {
            if( evt.id === 'dataviz_plot_0'){
                Plotly.restyle( evt.id, {
                    texttemplate: "%{value:.0f}"
                });
            }
        }
    });

* You can decide to display **lines and markers** (`documentation <https://plotly.com/javascript/reference/scatter/#scatter-mode>`_) for a scatter chart (ID ``dataviz_plot_1``), for example:

.. code-block:: javascript

    lizMap.events.on({
        'datavizplotloaded': (evt) => {
            if( evt.id === 'dataviz_plot_1'){
                Plotly.restyle( evt.id, {
                    mode: "lines+markers"
                });
            }
        }
    });

Types of charts
^^^^^^^^^^^^^^^

The dataviz module will aggregate every **traces** for all unique **X** values.

HTML templates
""""""""""""""

A trace must be referenced by ``{$y1}`` where ``1`` is the trace number in the table.

This example below will produce a single colored box, similar to the
`COVID demo <https://demo.lizmap.com/lizmap/index.php/view/map?repository=features&project=covid_19_fr>`_.

.. code-block:: html

    <style type="text/css">
    table.example-table {
        width: 100%;
        font-weight: bold;
        color:#4a4a4a;
        padding: 10px;
        border-spacing: 10px;
        border-collapse: separate;
    }
    table.example-table tr td {
        background-color: #fca487;
        border-radius: 5px;
        border: 10px solid #fff0;
        padding: 10px;
        margin: 10px;
        text-align: center;
    }
    </style>
    <table class="example-table">
        <tbody>
            <tr>
                <td>{$y1}</td>
            </tr>
        </tbody>
    </table>

.. image:: /images/publish-03-dataviz-html-plot.jpg
   :align: center
   :scale: 80%

Sunburst
""""""""

Have a look to Sunburst plot on the layer **Postes clés** in the
`landuse demo <https://demo.lizmap.com/lizmap/index.php/view/map?repository=features&project=land_use>`_.

Miscellaneous
^^^^^^^^^^^^^

* For **pie chart** : the items in the legend are ordered by X as a default behaviour.
* QGIS Field **aliases** are used in the tooltip when hovering the bar or pie slices, unless the trace has a
  **name**.

Examples
--------

You can visit the `Cats project <https://demo.lizmap.com>`_.
