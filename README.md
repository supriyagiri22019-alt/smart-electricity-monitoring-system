# smart-electricity-monitoring-system
smart electricity monitoring system software prototype
tener("submit", function (event) {
    event.preventDefault();
    errorMessage.textContent = "";

    const nameInput = document.getElementById("appliance-name");
    const powerInput = document.getElementById("power");
    const hoursInput = document.getElementById("hours");
    const tariffInput = document.getElementById("tariff");

    const name = name<script>
  const appliances = [];

  const form = document.getElementById("appliance-form");
  const errorMessage = document.getElementById("error-message");
  const resultsBody = document.getElementById("results-body");
  const chart = document.getElementById("chart");

  function formatRupees(amount) {
    return "₹" + amount.toFixed(2);
  }

  function addCell(row, value) {
    const cell = document.createElement("td");
    cell.textContent = value;
    row.appendChild(cell);
    return cell;
  }

  function showError(message, input) {
    errorMessage.textContent = message;

    if (input) {
      input.focus();
    }
  }

  form.addEventLisInput.value.trim();
    const power = powerInput.valueAsNumber;
    const hours = hoursInput.valueAsNumber;
    const tariff = tariffInput.valueAsNumber;

    if (name === "") {
      showError("Please enter an appliance name.", nameInput);
      return;
    }

    if (!Number.isFinite(power) || power <= 0) {
      showError(
        "Please enter a valid power rating greater than 0 W.",
        powerInput
      );
      return;
    }

    if (!Number.isFinite(hours) || hours < 0 || hours > 24) {
      showError(
        "Daily usage must be between 0 and 24 hours.",
        hoursInput
      );
      return;
    }

    if (!Number.isFinite(tariff) || tariff < 0) {
      showError(
        "Please enter a valid tariff of 0 or more ₹ per kWh.",
        tariffInput
      );
      return;
    }

    // Daily energy = (Power × Daily usage hours) / 1000.
    const dailyEnergy = (power * hours) / 1000;

    // Monthly energy assumes 30 days.
    const monthlyEnergy = dailyEnergy * 30;

    // Monthly cost = Monthly energy × Electricity tariff.
    const monthlyCost = monthlyEnergy * tariff;

    appliances.push({
      name,
      power,
      hours,
      tariff,
      dailyEnergy,
      monthlyEnergy,
      monthlyCost
    });

    form.reset();
    nameInput.focus();
    renderResults();
  });

  function renderResults() {
    resultsBody.replaceChildren();
    chart.replaceChildren();

    let totalDaily = 0;
    let totalMonthly = 0;
    let totalCost = 0;

    if (appliances.length === 0) {
      const emptyRow = document.createElement("tr");
      const emptyCell = document.createElement("td");

      emptyCell.colSpan = 8;
      emptyCell.className = "empty-message";
      emptyCell.textContent = "No appliances added yet.";

      emptyRow.appendChild(emptyCell);
      resultsBody.appendChild(emptyRow);

      const emptyChart = document.createElement("p");
      emptyChart.className = "empty-message";
      emptyChart.textContent = "Add an appliance to see the chart.";
      chart.appendChild(emptyChart);
    }

    appliances.forEach(function (appliance, index) {
      totalDaily += appliance.dailyEnergy;
      totalMonthly += appliance.monthlyEnergy;
      totalCost += appliance.monthlyCost;

      const row = document.createElement("tr");

      addCell(row, appliance.name);
      addCell(row, appliance.power.toFixed(2));
      addCell(row, appliance.hours.toFixed(2));
      addCell(row, appliance.dailyEnergy.toFixed(2));
      addCell(row, appliance.monthlyEnergy.toFixed(2));
      addCell(row, formatRupees(appliance.tariff));
      addCell(row, formatRupees(appliance.monthlyCost));

      const actionCell = document.createElement("td");
      const removeButton = document.createElement("button");

      removeButton.type = "button";
      removeButton.className = "remove-button";
      removeButton.textContent = "Remove";
      removeButton.setAttribute(
        "aria-label",
        "Remove " + appliance.name
      );

      removeButton.addEventListener("click", function () {
        appliances.splice(index, 1);
        renderResults();
      });

      actionCell.appendChild(removeButton);
      row.appendChild(actionCell);
      resultsBody.appendChild(row);
    });

    document.getElementById("total-daily").textContent =
      totalDaily.toFixed(2) + " kWh";

    document.getElementById("total-monthly").textContent =
      totalMonthly.toFixed(2) + " kWh";

    document.getElementById("total-cost").textContent =
      formatRupees(totalCost);

    if (appliances.length === 0) {
      return;
    }

    const maximumMonthlyEnergy = Math.max(
      ...appliances.map(function (appliance) {
        return appliance.monthlyEnergy;
      })
    );

    appliances.forEach(function (appliance) {
      const chartRow = document.createElement("div");
      chartRow.className = "chart-row";

      const chartName = document.createElement("span");
      chartName.className = "chart-name";
      chartName.textContent = appliance.name;

      const barTrack = document.createElement("div");
      barTrack.className = "bar-track";
      barTrack.setAttribute("role", "img");
      barTrack.setAttribute(
        "aria-label",
        appliance.name +
          ": " +
          appliance.monthlyEnergy.toFixed(2) +
          " kWh per month"
      );

      const bar = document.createElement("div");
      bar.className = "bar";

      let width = 0;

      if (maximumMonthlyEnergy > 0) {
        width =
          (appliance.monthlyEnergy / maximumMonthlyEnergy) * 100;
      }

      // Give zero-consumption appliances a small visible indicator.
      if (appliance.monthlyEnergy === 0) {
        width = 2;
      }

      bar.style.width = width + "%";
      barTrack.appendChild(bar);

      const chartValue = document.createElement("span");
      chartValue.className = "chart-value";
      chartValue.textContent =
        appliance.monthlyEnergy.toFixed(2) + " kWh";

      chartRow.appendChild(chartName);
      chartRow.appendChild(barTrack);
      chartRow.appendChild(chartValue);

      chart.appendChild(chartRow);
    });
  }

  // Display the initial empty state.
  renderResults();
</script>
