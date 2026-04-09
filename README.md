## Project Overview: Power Supply Unit (PSU) Upgrade
In this project, I performed a critical hardware overhaul on an existing high-performance PC build. The primary objective was to replace the original power supply with a more robust **EVGA 1000W 80 Plus Gold** unit to ensure stable power delivery for the system's demanding components, including a dedicated GPU and a multi-fan cooling array.

### Technical Execution
* **System Deconstruction:** I began by carefully disconnecting the existing cable web from the motherboard, GPU, and storage drives. This required methodical labeling and routing awareness to ensure a smooth transition to the new unit.
* **Component Integration:** I installed the new EVGA 1000W PSU into the dedicated basement shroud of the chassis. Given that this is a modular unit, I strategically selected only the necessary cables—SATA, PCIe, and the 24-pin ATX—to minimize clutter.
* **Thermal & Airflow Management:** A significant portion of the project involved managing the "rats nest" of cables common in high-wattage builds. I routed the braided cables through the chassis's grommets to maintain an unobstructed airflow path for the **Cooler Master air cooler** and the triple-intake RGB fan setup.
* **Testing & Verification:** After securing all connections, I performed a POST (Power-On Self-Test). I verified that the RGB lighting synchronized across the intake and exhaust fans and confirmed that the GPU was receiving consistent power through the dedicated PCIe rails.

### Key Hardware Handled
* **PSU:** EVGA SuperNOVA 1000 G+
* **Cooling:** Cooler Master Hyper Series CPU Tower & Multi-zone RGB LED Fans
* **Chassis:** Full-tower ATX case with integrated cable management channels

### Results
The upgrade was a success. By moving to a 1000W Gold-rated supply, I increased the system's power headroom and efficiency. The final build features a much cleaner internal aesthetic, improved thermal performance due to better cable routing, and the reliability needed for heavy gaming or workstation loads.

---

### Phase 1: Case Opening & Disassembly
Before any hardware can be swapped, the workspace must be prepared and the "shell" of the PC removed.

* **External Cable Removal:** Disconnecting the power cord, display cables (HDMI/DisplayPort), and peripherals to ensure the tower is completely isolated.
* **Side Panel Access:** Removing the thumb screws or fasteners from the side panels. For most modern cases, this involves removing the left-side panel to access the main components and the right-side panel for cable management.
* **Internal Clearing:** Identifying and moving existing cables that may obstruct the PSU mounting area (the "basement" or rear of the case).

### Phase 2: Preparing for PSU Installation
Once the case is open, the focus shifts to the power backbone of the system.

* **Component Inspection:** Checking the mounting points at the rear of the case to ensure compatibility with the new PSU form factor (typically ATX).
* **Cable Routing Strategy:** Planning the path for the 24-pin motherboard cable, CPU power, and PCIe cables to ensure maximum airflow and a clean aesthetic.
* **Safety Protocols:** Ensuring the technician is grounded to prevent **Electrostatic Discharge (ESD)**, which can lethally damage silicon components.

---

### Key Technical Goals
* **Maintain Hardware Integrity:** Execute the disassembly without stripping screws or scratching the chassis.
* **Organized Workflow:** Keeping track of different screw sizes (case screws vs. PSU screws) to ensure a seamless reassembly.
* **Foundation for Power:** Setting the stage for a successful boot-up by providing a clean, accessible environment for the new power source.


<img width="384" height="682" alt="IMAGE1" src="https://github.com/user-attachments/assets/ffe9ea9d-ddc5-4ba6-a3b8-88c7e9cc0c49" />


<img width="384" height="682" alt="IMAGE3" src="https://github.com/user-attachments/assets/cb7a4612-b05e-408e-a7c6-a9f643661037" />


<img width="384" height="682" alt="IMAGE2" src="https://github.com/user-attachments/assets/53f135ac-fedf-48f7-93ca-080c52448af0" />

---

## Project Phase: Component Isolation & Cable Management

This phase focuses on the "clean slate" stage of the installation. Before the new power supply can be seated, the old wiring must be meticulously extracted to prevent clutter and ensure that the new power delivery system has a clear, organized path to the components.

---

### Phase 3: Cable Extraction & SATA Management
This is the most detail-oriented part of the teardown, requiring careful handling of data and power connections.

* **SATA Cable De-routing:** Carefully unplugging the L-shaped SATA power connectors from SSDs, HDDs, or optical drives. This involves separating the **SATA Data** cables (which stay connected to the motherboard) from the **SATA Power** cables (which are removed with the old PSU).
* **Creating "Work Space":** Clearing the "basement" or the PSU shroud area. By removing the bulky, tangled web of old cables, you create the physical clearance necessary to slide the new unit into place without pinching wires.
* **Cable Sorting:** Identifying proprietary cables versus standard ones. This ensures that only the necessary wires are removed, leaving the case I/O (front panel buttons) intact.

### Phase 4: Wire Organization & Pre-Installation Prep
Organization here is the difference between a "rat's nest" of wires and a professional-grade build.

* **Wire Separation:** Grouping cables by their destination (e.g., Motherboard 24-pin, CPU 8-pin, and GPU PCIe). Keeping these separated *before* the new PSU is installed prevents overlapping and ensures the side panel will close easily later.
* **Pathfinding:** Identifying the best grommets and cutouts in the motherboard tray for the new wires to pass through. 
* **Strain Relief Check:** Ensuring that during the removal process, no tension was placed on the motherboard headers or drive ports, maintaining the physical integrity of the hardware.

---

### Technical Focus Points
* **Connector Safety:** Always pulling from the plastic connector head rather than the wires themselves to avoid internal fraying.
* **Cable Geometry:** Organizing wires into flat "ribbons" or bundles using zip ties or velcro straps to maximize airflow and minimize dust buildup.
* **Clearing the Intake:** Ensuring the area directly below the PSU mounting point is free of debris so the new fan can pull in fresh air efficiently.

<img width="384" height="682" alt="IMAGE4" src="https://github.com/user-attachments/assets/1638e14a-df33-4df2-9932-69c3cb330483" />

<img width="384" height="682" alt="IMAGE5" src="https://github.com/user-attachments/assets/d616cb64-e7fc-464e-a655-bd748a4edd04" />

<img width="384" height="682" alt="IMAGE6" src="https://github.com/user-attachments/assets/ad53b7d6-e660-430b-a76f-5c20003a7864" />

---

## Project Phase: Final Integration, Power Sequencing & Testing

The final phase of the project marks the transition from hardware assembly to functional validation. This stage ensures that the new Power Supply Unit (PSU) is not only physically secure but also correctly delivering the appropriate voltages to each critical subsystem.

---

### Phase 5: Final Cable Integration & Seating
With the workspace organized, the final connections are made to bring the system back to life.

* **Component Marriage:** Seating the high-gauge power connectors into their respective sockets. This includes the **24-pin ATX** (Motherboard), **8-pin EPS** (CPU), and **6+2-pin PCIe** (GPU) cables. A tactile "click" confirms a secure, arc-free connection.
* **Periphery Power:** Reconnecting the SATA power cables to storage drives and RGB controllers, ensuring that data-sensitive components have a stable power draw.
* **Final Physical Check:** Verifying that no cables are obstructing the movement of the CPU or GPU fans and that the PSU itself is firmly screwed into the chassis mounting bracket.

### Phase 6: System Validation & "The First Boot"
The moment of truth involves verifying the electrical integrity of the entire build.

* **Power-On Self-Test (POST):** Flipping the PSU rocker switch to the "I" position and engaging the case power button. Success is measured by the system successfully reaching the BIOS/UEFI screen.
* **Visual Confirmation:** Observing the **LED diagnostic lights** on the motherboard and any integrated RGB strips. Consistent lighting indicates that the 5V and 12V rails are operating within spec.
* **Thermal Verification:** Confirming that all cooling fans (Case, CPU, and PSU) are spinning freely. This ensures that the new power overhead is being managed by the system's thermal solutions.

---

### Success Criteria & Conclusion
* **Stable Power Delivery:** The system remains powered on without spontaneous restarts or "coil whine" from the new unit.
* **Clean Cable Management:** The rear side panel closes without resistance, indicating that cables are neatly routed and tied down.
* **Operational Readiness:** The PC is fully restored to a working state, now backed by a more efficient or higher-wattage power source, ready for high-performance tasks.


<img width="384" height="682" alt="IMAGE7" src="https://github.com/user-attachments/assets/4ca8a8fb-4445-492f-a114-3f58eaea0fc3" />

<img width="384" height="682" alt="IMAGE8" src="https://github.com/user-attachments/assets/09593d5e-0006-45c5-9e93-693523facc6a" />

<img width="384" height="682" alt="IMAGE9" src="https://github.com/user-attachments/assets/422bea81-0f27-45a3-b668-46f0f4d23f6a" />

---




<img width="384" height="682" alt="IMAGE1" src="https://github.com/user-attachments/assets/ffe9ea9d-ddc5-4ba6-a3b8-88c7e9cc0c49" />
<img width="384" height="682" alt="IMAGE2" src="https://github.com/user-attachments/assets/53f135ac-fedf-48f7-93ca-080c52448af0" />
<img width="384" height="682" alt="IMAGE3" src="https://github.com/user-attachments/assets/cb7a4612-b05e-408e-a7c6-a9f643661037" />
<img width="384" height="682" alt="IMAGE4" src="https://github.com/user-attachments/assets/1638e14a-df33-4df2-9932-69c3cb330483" />
<img width="384" height="682" alt="IMAGE5" src="https://github.com/user-attachments/assets/d616cb64-e7fc-464e-a655-bd748a4edd04" />

<img width="384" height="682" alt="IMAGE6" src="https://github.com/user-attachments/assets/ad53b7d6-e660-430b-a76f-5c20003a7864" />
<img width="384" height="682" alt="IMAGE7" src="https://github.com/user-attachments/assets/4ca8a8fb-4445-492f-a114-3f58eaea0fc3" />
<img width="384" height="682" alt="IMAGE9" src="https://github.com/user-attachments/assets/422bea81-0f27-45a3-b668-46f0f4d23f6a" />
<img width="384" height="682" alt="IMAGE8" src="https://github.com/user-attachments/assets/09593d5e-0006-45c5-9e93-693523facc6a" />

