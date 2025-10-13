<template>
  <div class="about">
    <!-- Title -->
    <h1 class="title">Enterprise Tool Management & Tracking</h1>

    <!-- Image -->
    <div class="image-container">
      <img
        src="@/assets/Align-EAM-Capabilities (1).webp"
        alt="AlignOps Enterprise Tool Management"
        class="photo"
      />
    </div>

    <!-- Content -->
    <section class="content">
      <h2>About AlignOps</h2>

      <p>
        <strong>Unified Dashboard:</strong>
        AlignOps provides a unified dashboard where you can monitor and manage all your tools across job sites and warehouses. This centralized view ensures you always know where your tools are, their status, and their availability.
      </p>

      <p>
        <strong>Real-Time Inventory Updates:</strong>
        Keep your inventory accurate with real-time updates as tools are checked out, transferred, or returned. AlignOps minimizes the risk of overstocking or understocking and enables smarter decisions with up-to-date data.
      </p>

      <p>
        <strong>Barcode and RFID Integration:</strong>
        Streamline your tool tracking using barcode and RFID technology. Scanning tools in and out automatically updates records, reducing manual errors and saving valuable time.
      </p>

      <p>
        <strong>GPS and Bluetooth Tracking:</strong>
        Know exactly where your equipment is. With GPS and Bluetooth tracking, AlignOps ensures you can locate misplaced or critical tools instantly.
      </p>

      <p>
        <strong>Custom Alerts and Notifications:</strong>
        Stay informed with automated alerts for overdue checkouts, maintenance schedules, and upcoming returns. AlignOps helps you prevent costly downtime and maintain productivity.
      </p>
    </section>
  </div>
</template>

<script setup lang="ts">
// Nothing fancy needed here unless you want logic
</script>

<style scoped>
.about {
  padding: 2rem;
  max-width: 900px;
  margin: 0 auto;
  font-family: system-ui, sans-serif;
  color: #dedede;
}

/* Title styling */
.title {
  text-align: center;
  margin-bottom: 1rem;
  font-size: 2rem;
  font-weight: 600;
  color: #8da1b6;
}

/* Image centered and sized nicely */
.image-container {
  display: flex;
  justify-content: center;
  margin-bottom: 2rem;
}

.photo {
  width: 100%;
  max-width: 700px;
  border-radius: 10px;
  box-shadow: 0 2px 10px rgba(209, 189, 189, 0.1);
}

/* Content below image */
.content {
  line-height: 1.6;
}

.content h2 {
  text-align: center;
  margin-bottom: 1.5rem;
}

.content p {
  margin-bottom: 1rem;
}

strong {
  color: #8d969f;
}
</style>
