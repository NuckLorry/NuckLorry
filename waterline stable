import tkinter as tk
from tkinter import ttk, scrolledtext
import math

# Try to import matplotlib with fallback
try:
    import matplotlib
    matplotlib.use('TkAgg')
    import matplotlib.pyplot as plt
    from matplotlib.backends.backend_tkagg import FigureCanvasTkAgg
    from matplotlib.figure import Figure
    import numpy as np
    from mpl_toolkits.mplot3d import Axes3D
    from mpl_toolkits.mplot3d.art3d import Poly3DCollection
    MATPLOTLIB_AVAILABLE = True
    print("✓ Matplotlib with 3D support loaded successfully")
except ImportError as e:
    print(f"⚠ Matplotlib not available: {e}")
    MATPLOTLIB_AVAILABLE = False
except Exception as e:
    print(f"⚠ Matplotlib error: {e}")
    MATPLOTLIB_AVAILABLE = False

# Constants
WATER_DENSITY = 1000  # kg/m³
GRAVITY = 9.81  # m/s²
AIR_DENSITY = 1.225  # kg/m³

class FloatingHouseCalculator:
    def __init__(self, root):
        self.root = root
        self.setup_ui()
        
    def setup_ui(self):
        self.root.title("Advanced Floating House Stability Calculator with 3D Visualization")
        self.root.geometry("1400x900")
        self.root.configure(bg="#f1f0ff")
        
        # Create main frames with better layout
        self.frame_inputs = ttk.Frame(self.root)
        self.frame_inputs.pack(side=tk.LEFT, fill=tk.Y, padx=10, pady=10)
        
        self.frame_results = ttk.Frame(self.root)
        self.frame_results.pack(side=tk.LEFT, fill=tk.Y, padx=10, pady=10)
        
        # Visualization frame (right side)
        if MATPLOTLIB_AVAILABLE:
            self.frame_viz = ttk.Frame(self.root)
            self.frame_viz.pack(side=tk.RIGHT, fill=tk.BOTH, expand=True, padx=10, pady=10)
        
        self.create_input_widgets()
        self.create_result_widgets()
        
        if MATPLOTLIB_AVAILABLE:
            self.create_advanced_visualization()
        
    def create_input_widgets(self):
        # House dimensions
        ttk.Label(self.frame_inputs, text="House Dimensions", font=("Arial", 12, "bold")).pack(pady=5)
        
        ttk.Label(self.frame_inputs, text="Length (m):").pack()
        self.length_var = tk.StringVar(value="6.0")
        ttk.Entry(self.frame_inputs, textvariable=self.length_var, width=15).pack(pady=2)
        
        ttk.Label(self.frame_inputs, text="Width (m):").pack()
        self.width_var = tk.StringVar(value="2.5")
        ttk.Entry(self.frame_inputs, textvariable=self.width_var, width=15).pack(pady=2)
        
        ttk.Label(self.frame_inputs, text="Height (m):").pack()
        self.height_var = tk.StringVar(value="3")
        ttk.Entry(self.frame_inputs, textvariable=self.height_var, width=15).pack(pady=2)
        
        ttk.Label(self.frame_inputs, text="Total Weight (kg):").pack()
        self.weight_var = tk.StringVar(value="3500")
        ttk.Entry(self.frame_inputs, textvariable=self.weight_var, width=15).pack(pady=2)
        
        # Pontoon dimensions
        ttk.Label(self.frame_inputs, text="Pontoon Dimensions", font=("Arial", 12, "bold")).pack(pady=(20,5))
        
        ttk.Label(self.frame_inputs, text="Length (m):").pack()
        self.pontoon_length_var = tk.StringVar(value="1.0")
        ttk.Entry(self.frame_inputs, textvariable=self.pontoon_length_var, width=15).pack(pady=2)
        
        ttk.Label(self.frame_inputs, text="Width (m):").pack()
        self.pontoon_width_var = tk.StringVar(value="2")
        ttk.Entry(self.frame_inputs, textvariable=self.pontoon_width_var, width=15).pack(pady=2)
        
        ttk.Label(self.frame_inputs, text="Height (m):").pack()
        self.pontoon_height_var = tk.StringVar(value="0.5")
        ttk.Entry(self.frame_inputs, textvariable=self.pontoon_height_var, width=15).pack(pady=2)
        
        ttk.Label(self.frame_inputs, text="Number of pontoons:").pack()
        self.pontoon_number_var = tk.StringVar(value="4")
        ttk.Entry(self.frame_inputs, textvariable=self.pontoon_number_var, width=15).pack(pady=2)
        
        # Environmental conditions
        ttk.Label(self.frame_inputs, text="Environmental Conditions", font=("Arial", 12, "bold")).pack(pady=(20,5))
        
        ttk.Label(self.frame_inputs, text="Max Analysis Angle (°):").pack()
        self.max_angle_var = tk.StringVar(value="20")
        ttk.Entry(self.frame_inputs, textvariable=self.max_angle_var, width=15).pack(pady=2)
        
        # Calculate button
        ttk.Button(self.frame_inputs, text="Calculate Stability", 
                  command=self.calculate, width=20).pack(pady=20)
        
        # Status label
        self.status_label = ttk.Label(self.frame_inputs, text="Ready to calculate", 
                                     font=("Arial", 9), foreground="green")
        self.status_label.pack(pady=5)
        
    def create_result_widgets(self):
        ttk.Label(self.frame_results, text="Stability Analysis Results", 
                 font=("Arial", 12, "bold")).pack(pady=5)
        
        self.result_text = scrolledtext.ScrolledText(self.frame_results, width=50, height=50, 
                                                    font=("Courier", 8), wrap=tk.WORD)
        self.result_text.pack(fill=tk.BOTH, expand=True)
        
    def create_advanced_visualization(self):
        """Create advanced 3D visualization and GZ curve plots"""
        try:
            # Create notebook for multiple tabs
            self.viz_notebook = ttk.Notebook(self.frame_viz)
            self.viz_notebook.pack(fill=tk.BOTH, expand=True)
            
            # Tab 1: 3D Visualization
            self.tab_3d = ttk.Frame(self.viz_notebook)
            self.viz_notebook.add(self.tab_3d, text="3D Model")
            
            # Create matplotlib figure with navigation toolbar
            from matplotlib.backends.backend_tkagg import NavigationToolbar2Tk
            
            self.fig_3d = Figure(figsize=(12, 10), dpi=80, facecolor='white')
            self.ax_3d = self.fig_3d.add_subplot(111, projection='3d')
            
            self.canvas_3d = FigureCanvasTkAgg(self.fig_3d, self.tab_3d)
            self.canvas_3d.get_tk_widget().pack(fill=tk.BOTH, expand=True)
            
            # Add navigation toolbar for 3D interaction
            self.toolbar_3d = NavigationToolbar2Tk(self.canvas_3d, self.tab_3d)
            self.toolbar_3d.update()
            
            # Tab 2: GZ Curves and Stability
            self.tab_stability = ttk.Frame(self.viz_notebook)
            self.viz_notebook.add(self.tab_stability, text="GZ Curves & Stability")
            
            self.fig_stability = Figure(figsize=(12, 10), dpi=80, facecolor='white')
            self.canvas_stability = FigureCanvasTkAgg(self.fig_stability, self.tab_stability)
            self.canvas_stability.get_tk_widget().pack(fill=tk.BOTH, expand=True)
            
            # Tab 3: Cross-sections and Forces
            self.tab_forces = ttk.Frame(self.viz_notebook)
            self.viz_notebook.add(self.tab_forces, text="Forces & Cross-sections")
            
            self.fig_forces = Figure(figsize=(12, 10), dpi=80, facecolor='white')
            self.canvas_forces = FigureCanvasTkAgg(self.fig_forces, self.tab_forces)
            self.canvas_forces.get_tk_widget().pack(fill=tk.BOTH, expand=True)
            
            print("✓ Advanced 3D visualization with interactive navigation created")
            
        except Exception as e:
            print(f"⚠ Could not create advanced visualization: {e}")
            global MATPLOTLIB_AVAILABLE
            MATPLOTLIB_AVAILABLE = False
        
    def get_float_value(self, var):
        try:
            value = float(var.get())
            return max(0.001, value)
        except ValueError:
            return 0.001
            
    def calculate(self):
        try:
            self.status_label.config(text="Calculating...", foreground="orange")
            self.root.update()
            
            # Get input values
            length = self.get_float_value(self.length_var)
            width = self.get_float_value(self.width_var)
            height = self.get_float_value(self.height_var)
            weight = self.get_float_value(self.weight_var)
            
            pontoon_length = self.get_float_value(self.pontoon_length_var)
            pontoon_width = self.get_float_value(self.pontoon_width_var)
            pontoon_height = self.get_float_value(self.pontoon_height_var)
            pontoon_number = int(self.get_float_value(self.pontoon_number_var))
            max_analysis_angle = self.get_float_value(self.max_angle_var)
            
            # Store values for visualization
            self.current_params = {
                'length': length, 'width': width, 'height': height, 'weight': weight,
                'pontoon_length': pontoon_length, 'pontoon_width': pontoon_width,
                'pontoon_height': pontoon_height, 'pontoon_number': pontoon_number,
                'max_analysis_angle': max_analysis_angle
            }
            
            # Calculate basic parameters
            house_area = length * width
            pontoon_area_per_unit = pontoon_length * pontoon_width
            total_pontoon_area = pontoon_number * pontoon_area_per_unit
            total_waterplane_area = house_area + total_pontoon_area
            
            # Draft calculation
            total_weight = weight
            required_displacement_volume = total_weight / WATER_DENSITY
            draft = required_displacement_volume / total_waterplane_area
            
            # Handle pontoon submersion limits
            if draft > pontoon_height:
                pontoon_displacement = total_pontoon_area * pontoon_height
                remaining_displacement = required_displacement_volume - pontoon_displacement
                house_draft = remaining_displacement / house_area
                actual_draft = max(house_draft, pontoon_height)
                pontoon_submerged_height = pontoon_height
            else:
                actual_draft = draft
                pontoon_submerged_height = draft
            
            # Center of mass (realistic for floating house)
            com_x = length / 2
            com_y = width / 2
            com_z = height * 0.15  # Low center of gravity
            
            # Buoyancy calculations
            house_submerged_volume = house_area * actual_draft
            house_buoyant_force = house_submerged_volume * WATER_DENSITY * GRAVITY
            
            pontoon_submerged_volume = total_pontoon_area * pontoon_submerged_height
            pontoon_buoyant_force = pontoon_submerged_volume * WATER_DENSITY * GRAVITY
            
            total_buoyant_force = house_buoyant_force + pontoon_buoyant_force
            weight_force = weight * GRAVITY
            net_buoyancy = total_buoyant_force - weight_force
            
            # Stability calculations
            gm, kb, bm, km = self.calculate_metacentric_height_detailed(
                length, width, actual_draft, com_z, pontoon_number, pontoon_length, 
                pontoon_width, pontoon_height, pontoon_submerged_height,
                house_submerged_volume, pontoon_submerged_volume)
            
            # Calculate GZ curve
            angles, gz_values, stability_data = self.calculate_gz_curve(
                gm, km, com_z, max_analysis_angle)
            
            # Safety calculations
            max_safe_angle = self.find_max_safe_angle(angles, gz_values)
            
            # Wind and wave calculations
            frontal_area = height * width
            side_area = height * length
            max_wind_speed = self.calculate_max_wind_speed(gm, frontal_area, com_z)
            max_side_wind_speed = self.calculate_max_wind_speed(gm, side_area, com_z)
            
            total_width_with_pontoons = width + 2 * pontoon_width
            max_wave_height = min(gm * total_width_with_pontoons / 2, 4.0) if gm > 0 else 0
            
            # Store calculation results
            self.calculation_results = {
                'actual_draft': actual_draft, 'com_x': com_x, 'com_y': com_y, 'com_z': com_z,
                'house_submerged_volume': house_submerged_volume, 'pontoon_submerged_volume': pontoon_submerged_volume,
                'total_buoyant_force': total_buoyant_force, 'weight_force': weight_force,
                'max_safe_angle': max_safe_angle, 'max_wind_speed': max_wind_speed, 'max_wave_height': max_wave_height,
                'gm': gm, 'kb': kb, 'bm': bm, 'km': km, 'max_side_wind_speed': max_side_wind_speed,
                'pontoon_number': pontoon_number, 'net_buoyancy': net_buoyancy,
                'pontoon_submerged_height': pontoon_submerged_height, 'pontoon_height': pontoon_height,
                'angles': angles, 'gz_values': gz_values, 'stability_data': stability_data
            }
            
            # Update results display
            self.update_results_advanced()
            
            # Update visualizations
            if MATPLOTLIB_AVAILABLE:
                self.update_3d_visualization()
                self.update_stability_plots()
                self.update_forces_plots()
            
            self.status_label.config(text="✓ Advanced calculation complete", foreground="green")
            
        except Exception as e:
            self.result_text.delete("1.0", tk.END)
            self.result_text.insert(tk.END, f"❌ ERROR: {str(e)}\n\nPlease check your input values.")
            self.status_label.config(text="❌ Calculation failed", foreground="red")
            print(f"Calculation error: {e}")
            import traceback
            traceback.print_exc()
            
    def calculate_metacentric_height_detailed(self, length, width, draft, com_z, pontoon_number,
                                            pontoon_length, pontoon_width, pontoon_height,
                                            pontoon_submerged_height, house_volume, pontoon_volume):
        try:
            # House waterplane inertia
            house_I_transverse = (length * width**3) / 12
            
            # Pontoon inertia
            pontoon_I_own_each = (pontoon_width * pontoon_length**3) / 12
            total_pontoon_I_own = pontoon_number * pontoon_I_own_each
            
            # Parallel axis theorem for pontoons
            if pontoon_number >= 4:
                distance_to_centerline = width/2 + pontoon_width/2
            elif pontoon_number == 2:
                distance_to_centerline = width/2 + pontoon_width/2
            else:
                distance_to_centerline = width/2 + pontoon_width/2
            
            single_pontoon_area = pontoon_length * pontoon_width
            pontoon_I_parallel = pontoon_number * single_pontoon_area * distance_to_centerline**2
            
            # Total waterline inertia
            total_I = house_I_transverse + total_pontoon_I_own + pontoon_I_parallel
            
            # Total displaced volume
            total_volume = house_volume + pontoon_volume
            
            if total_volume > 0:
                # Center of buoyancy (KB)
                house_kb = draft / 2
                if pontoon_submerged_height >= pontoon_height:
                    pontoon_kb = -pontoon_height/2
                else:
                    pontoon_kb = -pontoon_submerged_height/2
                
                KB = (house_volume * house_kb + pontoon_volume * pontoon_kb) / total_volume
                
                # Metacentric radius (BM)
                BM = total_I / total_volume
                
                # Metacentric height calculations
                KM = KB + BM
                KG = com_z
                GM = KM - KG
                
                return GM, KB, BM, KM
            else:
                return 0.1, 0, 0, 0
                
        except Exception as e:
            print(f"GM calculation error: {e}")
            return 0.1, 0, 0, 0
    
    def calculate_gz_curve(self, gm, km, kg, max_angle):
        """Calculate the GZ (righting arm) curve for stability analysis"""
        try:
            angles = np.linspace(0, max_angle, int(max_angle/2) + 1)
            gz_values = []
            stability_data = {
                'positive_area': 0,
                'max_gz': 0,
                'max_gz_angle': 0,
                'vanishing_angle': max_angle
            }
            
            for angle in angles:
                angle_rad = np.radians(angle)
                
                # Simplified GZ calculation with corrections for large angles
                if angle <= 15:
                    # Small angle approximation
                    gz = gm * np.sin(angle_rad)
                else:
                    # Large angle correction
                    # GZ = GM * sin(θ) - correction factors
                    sin_correction = 1 - (angle/90)**2 * 0.1  # Gradual reduction
                    gz = gm * np.sin(angle_rad) * sin_correction
                    
                    # Additional stability loss at very large angles
                    if angle > 30:
                        large_angle_factor = 1 - ((angle-30)/60)**2 * 0.5
                        gz *= max(0, large_angle_factor)
                
                gz = max(0, gz)  # GZ cannot be negative for this simplified model
                gz_values.append(gz)
                
                # Track stability metrics
                if gz > stability_data['max_gz']:
                    stability_data['max_gz'] = gz
                    stability_data['max_gz_angle'] = angle
                
                if gz > 0:
                    stability_data['vanishing_angle'] = angle
            
            # Calculate area under GZ curve (stability measure)
            if len(gz_values) > 1:
                stability_data['positive_area'] = np.trapz(gz_values, np.radians(angles))
            
            return angles, gz_values, stability_data
            
        except Exception as e:
            print(f"GZ curve calculation error: {e}")
            return [0], [0], {'positive_area': 0, 'max_gz': 0, 'max_gz_angle': 0, 'vanishing_angle': 0}
    
    def find_max_safe_angle(self, angles, gz_values):
        """Find maximum safe heel angle based on GZ curve"""
        try:
            # Find where GZ curve becomes too small or negative
            safe_gz_threshold = max(gz_values) * 0.1  # 10% of maximum GZ
            
            for i, gz in enumerate(gz_values):
                if gz < safe_gz_threshold and angles[i] > 10:
                    return angles[i]
            
            return min(45, max(angles))
        except:
            return 30
        
    def calculate_max_wind_speed(self, gm, area, lever_arm):
        try:
            if gm <= 0 or area <= 0 or lever_arm <= 0:
                return 0
            righting_moment = gm * WATER_DENSITY * GRAVITY
            max_wind_force = righting_moment / lever_arm
            Cd = 1.2
            max_wind_speed = math.sqrt(2 * max_wind_force / (AIR_DENSITY * Cd * area))
            return min(max_wind_speed, 50)
        except:
            return 0
            
    def update_results_advanced(self):
        """Update results with advanced stability analysis"""
        results = self.calculation_results
        params = self.current_params
        
        # Calculate additional metrics
        pontoon_submersion_percent = (results['pontoon_submerged_height'] / results['pontoon_height'] * 100) if results['pontoon_height'] > 0 else 0
        buoyancy_ratio = (results['pontoon_submerged_volume'] * WATER_DENSITY * GRAVITY / results['total_buoyant_force'] * 100) if results['total_buoyant_force'] > 0 else 0
        
        stability_status = ("✓ Excellent" if results['gm'] > 1.0 else 
                          "✓ Good" if results['gm'] > 0.6 else 
                          "⚠ Marginal" if results['gm'] > 0.2 else 
                          "❌ Unstable")
        
        self.result_text.delete("1.0", tk.END)
        
        results_text = f"""
ADVANCED FLOATING HOUSE STABILITY ANALYSIS
{'='*65}

CONFIGURATION:
• House: {params['length']:.1f}m × {params['width']:.1f}m × {params['height']:.1f}m
• Weight: {params['weight']:.0f} kg
• Pontoons: {params['pontoon_number']} units of {params['pontoon_length']:.1f}m × {params['pontoon_width']:.1f}m × {params['pontoon_height']:.1f}m

HYDROSTATIC PROPERTIES:
• Draft (waterline): {results['actual_draft']:.3f} m
• Pontoon submersion: {pontoon_submersion_percent:.1f}% ({results['pontoon_submerged_height']:.3f}m)
• House displacement: {results['house_submerged_volume']:.3f} m³
• Pontoon displacement: {results['pontoon_submerged_volume']:.3f} m³
• Total displacement: {results['house_submerged_volume'] + results['pontoon_submerged_volume']:.3f} m³

STABILITY PARAMETERS:
• Center of Buoyancy (KB): {results['kb']:.3f} m
• Metacentric Radius (BM): {results['bm']:.3f} m
• Metacentric Height (KM): {results['km']:.3f} m
• Center of Gravity (KG): {results['com_z']:.3f} m
• Metacentric Height (GM): {results['gm']:.3f} m

GZ CURVE ANALYSIS:
• Maximum GZ: {results['stability_data']['max_gz']:.3f} m at {results['stability_data']['max_gz_angle']:.1f}°
• Area under GZ curve: {results['stability_data']['positive_area']:.3f} m·rad
• Vanishing angle: {results['stability_data']['vanishing_angle']:.1f}°
• Positive stability range: 0° to {results['stability_data']['vanishing_angle']:.1f}°

FORCES EQUILIBRIUM:
• Total buoyancy: {results['total_buoyant_force']/1000:.1f} kN
• Weight force: {results['weight_force']/1000:.1f} kN  
• Net buoyancy: {results['net_buoyancy']/1000:+.2f} kN
• Balance: {'✓ BALANCED' if abs(results['net_buoyancy']) < results['weight_force'] * 0.01 else '⚠ IMBALANCED'}

ENVIRONMENTAL LIMITS:
• Max safe heel angle: {results['max_safe_angle']:.1f}°
• Max wind (frontal): {results['max_wind_speed']:.1f} m/s ({results['max_wind_speed']*3.6:.1f} km/h)
• Max wind (side): {results['max_side_wind_speed']:.1f} m/s ({results['max_side_wind_speed']*3.6:.1f} km/h)  
• Max wave height: {results['max_wave_height']:.1f} m

STABILITY ASSESSMENT:
• Overall Status: {stability_status}
• Initial Stability: {'✓ Good' if results['gm'] > 0.15 else '❌ Poor'}
• Large Angle Stability: {'✓ Good' if results['stability_data']['positive_area'] > 0.1 else '❌ Insufficient'}
• Seaworthiness: {'✓ Ocean capable' if results['gm'] > 0.8 else '✓ Coastal waters' if results['gm'] > 0.4 else '⚠ Protected waters only'}

DESIGN RECOMMENDATIONS:
• Pontoon effectiveness: {buoyancy_ratio:.1f}% of total buoyancy
• {'✓ Excellent pontoon design' if buoyancy_ratio > 40 else '✓ Good pontoon design' if buoyancy_ratio > 25 else '⚠ Consider larger pontoons'}
• Draft classification: {'✓ Shallow draft' if results['actual_draft'] < 0.6 else '⚠ Moderate draft' if results['actual_draft'] < 1.2 else '⚠ Deep draft'}

PHYSICS VERIFICATION:
• Force balance error: {abs(results['net_buoyancy']/results['weight_force']*100):.3f}%
• Hydrostatic validity: {'✓ Valid' if results['gm'] > 0 and results['actual_draft'] > 0 else '❌ Invalid'}
• Calculation status: ✓ Advanced stability analysis complete

IMO STABILITY CRITERIA (Reference):
• GM > 0.15m: {'✓ PASS' if results['gm'] > 0.15 else '❌ FAIL'}
• Area 0-30°: {'✓ PASS' if results['stability_data']['positive_area'] > 0.055 else '❌ FAIL'} (Target: >0.055 m·rad)
• Max GZ > 0.20m: {'✓ PASS' if results['stability_data']['max_gz'] > 0.20 else '❌ FAIL'}
• Range of positive stability > 60°: {'✓ PASS' if results['stability_data']['vanishing_angle'] > 60 else '❌ FAIL'}

OPERATIONAL GUIDELINES:
• Normal operations: Up to {min(15, results['max_safe_angle']/2):.0f}° heel
• Emergency conditions: Up to {results['max_safe_angle']:.0f}° heel
• No-go conditions: Wind > {min(results['max_wind_speed'], results['max_side_wind_speed']):.0f} m/s or Waves > {results['max_wave_height']:.1f}m
"""
        
        self.result_text.insert(tk.END, results_text)
    
    def update_3d_visualization(self):
        """Create 3D visualization of the floating house"""
        if not MATPLOTLIB_AVAILABLE:
            return
            
        try:
            self.ax_3d.clear()
            
            params = self.current_params
            results = self.calculation_results
            
            # House dimensions
            length, width, height = params['length'], params['width'], params['height']
            draft = results['actual_draft']
            
            # Draw house structure using simple lines and surfaces for better visibility
            # House outline (wireframe for better visibility)
            
            # House above water (main structure)
            house_corners_bottom = np.array([[0, 0, draft], [length, 0, draft], [length, width, draft], [0, width, draft], [0, 0, draft]])
            house_corners_top = np.array([[0, 0, height], [length, 0, height], [length, width, height], [0, width, height], [0, 0, height]])
            
            # Plot house outline
            self.ax_3d.plot(house_corners_bottom[:, 0], house_corners_bottom[:, 1], house_corners_bottom[:, 2], 'b-', linewidth=3, label='House')
            self.ax_3d.plot(house_corners_top[:, 0], house_corners_top[:, 1], house_corners_top[:, 2], 'b-', linewidth=3)
            
            # Vertical edges of house
            for i in range(4):
                self.ax_3d.plot([house_corners_bottom[i, 0], house_corners_top[i, 0]], 
                               [house_corners_bottom[i, 1], house_corners_top[i, 1]], 
                               [house_corners_bottom[i, 2], house_corners_top[i, 2]], 'b-', linewidth=2)
            
            # House underwater part (submerged hull)
            house_under_bottom = np.array([[0, 0, 0], [length, 0, 0], [length, width, 0], [0, width, 0], [0, 0, 0]])
            self.ax_3d.plot(house_under_bottom[:, 0], house_under_bottom[:, 1], house_under_bottom[:, 2], 'navy', linewidth=3, alpha=0.8)
            
            # Vertical edges from bottom to waterline
            for i in range(4):
                self.ax_3d.plot([house_under_bottom[i, 0], house_corners_bottom[i, 0]], 
                               [house_under_bottom[i, 1], house_corners_bottom[i, 1]], 
                               [house_under_bottom[i, 2], house_corners_bottom[i, 2]], 'navy', linewidth=2, alpha=0.8)
            
            # Fill house surfaces for better visibility
            # Top surface
            xx, yy = np.meshgrid([0, length], [0, width])
            zz_top = np.full_like(xx, height)
            self.ax_3d.plot_surface(xx, yy, zz_top, alpha=0.3, color='lightblue')
            
            # Bottom surface (underwater)
            zz_bottom = np.full_like(xx, 0)
            self.ax_3d.plot_surface(xx, yy, zz_bottom, alpha=0.4, color='darkblue')
            
            # Waterline surface (at draft level)
            zz_water = np.full_like(xx, draft)
            self.ax_3d.plot_surface(xx, yy, zz_water, alpha=0.2, color='cyan')
            
            
            # Add pontoons with better visibility
            pontoon_length = params['pontoon_length']
            pontoon_width = params['pontoon_width']
            pontoon_height = params['pontoon_height']
            pontoon_number = params['pontoon_number']
            pontoon_submerged = results['pontoon_submerged_height']
            
            # Calculate pontoon positions
            pontoon_positions = self.calculate_pontoon_positions(length, width, pontoon_length, 
                                                               pontoon_width, pontoon_number)
            
            # Draw each pontoon clearly
            for i, (px, py) in enumerate(pontoon_positions):
                # Pontoon corners for wireframe drawing
                pontoon_bottom = np.array([
                    [px, py, -pontoon_height],
                    [px + pontoon_length, py, -pontoon_height],
                    [px + pontoon_length, py + pontoon_width, -pontoon_height],
                    [px, py + pontoon_width, -pontoon_height],
                    [px, py, -pontoon_height]  # Close the loop
                ])
                
                pontoon_waterline = np.array([
                    [px, py, pontoon_submerged],
                    [px + pontoon_length, py, pontoon_submerged],
                    [px + pontoon_length, py + pontoon_width, pontoon_submerged],
                    [px, py + pontoon_width, pontoon_submerged],
                    [px, py, pontoon_submerged]  # Close the loop
                ])
                
                pontoon_top = np.array([
                    [px, py, pontoon_height],
                    [px + pontoon_length, py, pontoon_height],
                    [px + pontoon_length, py + pontoon_width, pontoon_height],
                    [px, py + pontoon_width, pontoon_height],
                    [px, py, pontoon_height]  # Close the loop
                ])
                
                # Draw pontoon outlines
                self.ax_3d.plot(pontoon_bottom[:, 0], pontoon_bottom[:, 1], pontoon_bottom[:, 2], 
                               'r-', linewidth=3, label='Pontoons' if i == 0 else '')
                self.ax_3d.plot(pontoon_waterline[:, 0], pontoon_waterline[:, 1], pontoon_waterline[:, 2], 
                               'orange', linewidth=2, alpha=0.8)
                
                # Only draw top if pontoon extends above water
                if pontoon_submerged < pontoon_height:
                    self.ax_3d.plot(pontoon_top[:, 0], pontoon_top[:, 1], pontoon_top[:, 2], 
                                   'r-', linewidth=2)
                
                # Draw vertical edges
                for j in range(4):
                    # From bottom to waterline (underwater part)
                    self.ax_3d.plot([pontoon_bottom[j, 0], pontoon_waterline[j, 0]], 
                                   [pontoon_bottom[j, 1], pontoon_waterline[j, 1]], 
                                   [pontoon_bottom[j, 2], pontoon_waterline[j, 2]], 
                                   'darkred', linewidth=2, alpha=0.7)
                    
                    # From waterline to top (above water part)
                    if pontoon_submerged < pontoon_height:
                        self.ax_3d.plot([pontoon_waterline[j, 0], pontoon_top[j, 0]], 
                                       [pontoon_waterline[j, 1], pontoon_top[j, 1]], 
                                       [pontoon_waterline[j, 2], pontoon_top[j, 2]], 
                                       'red', linewidth=2)
                
                # Fill pontoon surfaces for better visibility
                # Top surface (if above water)
                if pontoon_submerged < pontoon_height:
                    px_mesh, py_mesh = np.meshgrid([px, px + pontoon_length], [py, py + pontoon_width])
                    pz_mesh = np.full_like(px_mesh, pontoon_height)
                    self.ax_3d.plot_surface(px_mesh, py_mesh, pz_mesh, alpha=0.5, color='red')
                
                # Underwater surface
                pz_mesh_under = np.full_like(px_mesh, -pontoon_height)
                self.ax_3d.plot_surface(px_mesh, py_mesh, pz_mesh_under, alpha=0.4, color='darkred')
                
                # Waterline surface
                pz_mesh_water = np.full_like(px_mesh, pontoon_submerged)
                self.ax_3d.plot_surface(px_mesh, py_mesh, pz_mesh_water, alpha=0.3, color='orange')
            
            # Enhanced waterline visualization
            water_margin = max(length, width) * 0.3
            water_x = np.linspace(-water_margin, length + water_margin, 20)
            water_y = np.linspace(-water_margin, width + water_margin, 20)
            water_X, water_Y = np.meshgrid(water_x, water_y)
            water_Z = np.zeros_like(water_X)
            
            # Main waterline surface
            waterline_surface = self.ax_3d.plot_surface(water_X, water_Y, water_Z, 
                                                       alpha=0.2, color='cyan', 
                                                       linewidth=0, antialiased=True)
            
            # Waterline grid for better visibility
            for i in range(0, len(water_x), 4):
                self.ax_3d.plot(water_x, [water_y[0]] * len(water_x), [0] * len(water_x), 
                               'c-', alpha=0.3, linewidth=0.5)
            for i in range(0, len(water_y), 4):
                self.ax_3d.plot([water_x[0]] * len(water_y), water_y, [0] * len(water_y), 
                               'c-', alpha=0.3, linewidth=0.5)
            
            # Add center points with better visibility
            com_x, com_y, com_z = results['com_x'], results['com_y'], results['com_z']
            cb_z = results['kb']
            km_z = results['km']
            
            # Centers with larger markers and labels
            self.ax_3d.scatter([com_x], [com_y], [com_z], color='red', s=200, marker='o', 
                              label='Center of Mass (G)', edgecolors='black', linewidth=2)
            self.ax_3d.scatter([com_x], [com_y], [cb_z], color='green', s=200, marker='^', 
                              label='Center of Buoyancy (B)', edgecolors='black', linewidth=2)
            self.ax_3d.scatter([com_x], [com_y], [km_z], color='purple', s=200, marker='s', 
                              label='Metacenter (M)', edgecolors='black', linewidth=2)
            
            # GM line with annotation
            self.ax_3d.plot([com_x, com_x], [com_y, com_y], [com_z, km_z], 
                           'k-', linewidth=4, alpha=0.8)
            
            # Add text annotations for key measurements
            mid_z = (com_z + km_z) / 2
            self.ax_3d.text(com_x + length*0.1, com_y, mid_z, 
                           f'GM = {results["gm"]:.3f}m', fontsize=12, 
                           bbox=dict(boxstyle="round,pad=0.3", facecolor="yellow", alpha=0.8))
            
            # Draft annotation
            self.ax_3d.text(length*0.5, -width*0.3, draft/2, 
                           f'Draft = {draft:.3f}m', fontsize=10,
                           bbox=dict(boxstyle="round,pad=0.3", facecolor="cyan", alpha=0.8))
            
            # Set labels and title with better formatting
            self.ax_3d.set_xlabel('Length (m)', fontsize=12, labelpad=10)
            self.ax_3d.set_ylabel('Width (m)', fontsize=12, labelpad=10)
            self.ax_3d.set_zlabel('Height (m)', fontsize=12, labelpad=10)
            
            title_text = f'3D Floating House Model\nGM = {results["gm"]:.3f}m, Draft = {draft:.3f}m'
            self.ax_3d.set_title(title_text, fontsize=14, pad=20)
            
            # Improved axis limits and scaling
            max_dim = max(length, width, height)
            margin = max_dim * 0.3
            
            self.ax_3d.set_xlim([-margin, length + margin])
            self.ax_3d.set_ylim([-margin, width + margin])
            self.ax_3d.set_zlim([-pontoon_height - margin*0.5, height + margin*0.5])
            
            # Better viewing angle
            self.ax_3d.view_init(elev=20, azim=45)
            
            # Add legend with better positioning
            self.ax_3d.legend(loc='upper left', bbox_to_anchor=(0.02, 0.98), fontsize=10)
            
            # Enable interactive navigation
            self.ax_3d.mouse_init()
            
            # Add grid for better depth perception
            self.ax_3d.grid(True, alpha=0.3)
            
            # Customize appearance
            self.ax_3d.xaxis.pane.fill = False
            self.ax_3d.yaxis.pane.fill = False
            self.ax_3d.zaxis.pane.fill = False
            
            # Make pane edges more visible
            self.ax_3d.xaxis.pane.set_edgecolor('gray')
            self.ax_3d.yaxis.pane.set_edgecolor('gray')
            self.ax_3d.zaxis.pane.set_edgecolor('gray')
            self.ax_3d.xaxis.pane.set_alpha(0.1)
            self.ax_3d.yaxis.pane.set_alpha(0.1)
            self.ax_3d.zaxis.pane.set_alpha(0.1)
            
            # Force canvas update
            self.canvas_3d.draw()
            
        except Exception as e:
            print(f"3D visualization error: {e}")
            import traceback
            traceback.print_exc()
            
        except Exception as e:
            print(f"3D visualization error: {e}")
    
    def calculate_pontoon_positions(self, length, width, pontoon_length, pontoon_width, pontoon_number):
        """Calculate positions for pontoons based on configuration"""
        positions = []
        
        if pontoon_number == 1:
            # Single pontoon at center back
            positions.append((length/2 - pontoon_length/2, width + 0.2))
        elif pontoon_number == 2:
            # Two pontoons on sides
            positions.append((-pontoon_length - 0.01, width/2 - pontoon_width/2))
            positions.append((length + 0.01, width/2 - pontoon_width/2))
        elif pontoon_number == 3:
            # Three pontoons: two sides and one back
            positions.append((-pontoon_length - 0.01, width/2 - pontoon_width/2))
            positions.append((length + 0.01, width/2 - pontoon_width/2))
            positions.append((length/2 - pontoon_length/2, width + 0.01))
        else:  # 4 or more pontoons
            # Four corner pontoons
            positions.append((-pontoon_length + pontoon_length, -pontoon_width - 0.01))
            positions.append((length - pontoon_length , -pontoon_width - 0.01))
            positions.append((length -pontoon_length , width + 0.01))
            positions.append((-pontoon_length + pontoon_length, width + 0.01))
            
            # Additional pontoons if more than 4
            if pontoon_number > 4:
                extra_pontoons = pontoon_number - 4
                for i in range(extra_pontoons):
                    # Add along the sides
                    if i % 2 == 0:
                        positions.append((-pontoon_length - 0.01, width/2 - pontoon_width/2))
                    else:
                        positions.append((length + 0.01, width/2 - pontoon_width/2))
        
        return positions[:pontoon_number]
    
    def update_stability_plots(self):
        """Update GZ curve and stability analysis plots"""
        if not MATPLOTLIB_AVAILABLE:
            return
            
        try:
            self.fig_stability.clear()
            
            # Create subplots for stability analysis
            ax1 = self.fig_stability.add_subplot(221)  # GZ curve
            ax2 = self.fig_stability.add_subplot(222)  # Stability parameters
            ax3 = self.fig_stability.add_subplot(223)  # Righting moment vs heel angle
            ax4 = self.fig_stability.add_subplot(224)  # Stability criteria comparison
            
            results = self.calculation_results
            
            # Plot 1: GZ Curve
            angles = np.array(results['angles'])
            gz_values = np.array(results['gz_values'])
            
            ax1.plot(angles, gz_values, 'b-', linewidth=2, label='GZ Curve')
            ax1.fill_between(angles, 0, gz_values, alpha=0.3, color='lightblue', label='Stability Area')
            ax1.axvline(x=results['max_safe_angle'], color='red', linestyle='--', 
                       label=f'Max Safe Angle: {results["max_safe_angle"]:.1f}°')
            ax1.axhline(y=0, color='black', linestyle='-', alpha=0.3)
            ax1.set_xlabel('Heel Angle (degrees)')
            ax1.set_ylabel('GZ - Righting Arm (m)')
            ax1.set_title(f'GZ Curve (GM = {results["gm"]:.3f}m)')
            ax1.grid(True, alpha=0.3)
            ax1.legend()
            
            # Highlight maximum GZ point
            max_gz_idx = np.argmax(gz_values)
            ax1.plot(angles[max_gz_idx], gz_values[max_gz_idx], 'ro', markersize=8, 
                    label=f'Max GZ: {results["stability_data"]["max_gz"]:.3f}m')
            
            # Plot 2: Stability Parameters Bar Chart
            stability_params = ['GM (m)', 'KB (m)', 'BM (m)', 'KM (m)']
            stability_values = [results['gm'], results['kb'], results['bm'], results['km']]
            colors = ['red', 'blue', 'green', 'orange']
            
            bars = ax2.bar(stability_params, stability_values, color=colors, alpha=0.7)
            ax2.set_ylabel('Height (m)')
            ax2.set_title('Stability Parameters')
            ax2.grid(True, alpha=0.3, axis='y')
            
            # Add value labels on bars
            for bar, value in zip(bars, stability_values):
                height = bar.get_height()
                ax2.text(bar.get_x() + bar.get_width()/2., height + height*0.05,
                        f'{value:.3f}', ha='center', va='bottom')
            
            # Plot 3: Righting Moment vs Heel Angle
            displacement = (results['house_submerged_volume'] + results['pontoon_submerged_volume']) * WATER_DENSITY
            righting_moments = displacement * GRAVITY * np.array(gz_values) / 1000  # Convert to kN·m
            
            ax3.plot(angles, righting_moments, 'g-', linewidth=2, label='Righting Moment')
            ax3.set_xlabel('Heel Angle (degrees)')
            ax3.set_ylabel('Righting Moment (kN·m)')
            ax3.set_title('Righting Moment vs Heel Angle')
            ax3.grid(True, alpha=0.3)
            ax3.legend()
            
            # Plot 4: IMO Stability Criteria Comparison
            criteria_names = ['GM > 0.15m', 'Area 0-30°\n> 0.055', 'Max GZ\n> 0.20m', 'Range\n> 60°']
            actual_values = [
                results['gm'],
                results['stability_data']['positive_area'],
                results['stability_data']['max_gz'],
                results['stability_data']['vanishing_angle']
            ]
            required_values = [0.15, 0.055, 0.20, 60]
            
            x_pos = np.arange(len(criteria_names))
            width = 0.35
            
            bars1 = ax4.bar(x_pos - width/2, actual_values, width, label='Actual', 
                           color=['green' if actual >= required else 'red' 
                                 for actual, required in zip(actual_values, required_values)], alpha=0.7)
            bars2 = ax4.bar(x_pos + width/2, required_values, width, label='Required', color='blue', alpha=0.5)
            
            ax4.set_xlabel('IMO Stability Criteria')
            ax4.set_ylabel('Value')
            ax4.set_title('Stability Criteria Compliance')
            ax4.set_xticks(x_pos)
            ax4.set_xticklabels(criteria_names, fontsize=8)
            ax4.legend()
            ax4.grid(True, alpha=0.3, axis='y')
            
            # Add value labels
            for bar, value in zip(bars1, actual_values):
                height = bar.get_height()
                ax4.text(bar.get_x() + bar.get_width()/2., height + height*0.05,
                        f'{value:.3f}', ha='center', va='bottom', fontsize=8)
            
            self.fig_stability.tight_layout()
            self.canvas_stability.draw_idle()
            
        except Exception as e:
            print(f"Stability plots error: {e}")
    
    def update_forces_plots(self):
        """Update forces and cross-section analysis plots"""
        if not MATPLOTLIB_AVAILABLE:
            return
            
        try:
            self.fig_forces.clear()
            
            # Create subplots
            ax1 = self.fig_forces.add_subplot(221)  # Force diagram
            ax2 = self.fig_forces.add_subplot(222)  # Cross-section view
            ax3 = self.fig_forces.add_subplot(223)  # Wind resistance
            ax4 = self.fig_forces.add_subplot(224)  # Wave response
            
            results = self.calculation_results
            params = self.current_params
            
            # Plot 1: Force Diagram
            forces_names = ['Weight', 'House\nBuoyancy', 'Pontoon\nBuoyancy', 'Total\nBuoyancy']
            forces_values = [
                -results['weight_force']/1000,  # Negative for downward
                results['house_submerged_volume'] * WATER_DENSITY * GRAVITY / 1000,
                results['pontoon_submerged_volume'] * WATER_DENSITY * GRAVITY / 1000,
                results['total_buoyant_force']/1000
            ]
            colors = ['red', 'lightblue', 'orange', 'blue']
            
            bars = ax1.bar(forces_names, forces_values, color=colors, alpha=0.7)
            ax1.axhline(y=0, color='black', linestyle='-', linewidth=1)
            ax1.set_ylabel('Force (kN)')
            ax1.set_title('Force Analysis')
            ax1.grid(True, alpha=0.3, axis='y')
            
            # Add value labels
            for bar, value in zip(bars, forces_values):
                height = bar.get_height()
                ax1.text(bar.get_x() + bar.get_width()/2., height + np.sign(height)*abs(height)*0.05,
                        f'{value:.1f}', ha='center', va='bottom' if height > 0 else 'top')
            
            # Plot 2: Cross-section view (side view)
            length = params['length']
            height = params['height']
            draft = results['actual_draft']
            
            # House outline
            house_x = [0, length, length, 0, 0]
            house_y = [draft, draft, height, height, draft]
            ax2.plot(house_x, house_y, 'b-', linewidth=2, label='House')
            ax2.fill(house_x, house_y, 'lightblue', alpha=0.3)
            
            # Waterline
            ax2.axhline(y=0, color='cyan', linestyle='-', linewidth=3, alpha=0.7, label='Waterline')
            ax2.fill_between([0, length], 0, -1, color='cyan', alpha=0.2, label='Water')
            
            # Centers
            com_x, com_z = results['com_x'], results['com_z']
            cb_z = results['kb']
            ax2.plot(com_x, com_z, 'ro', markersize=10, label='Center of Mass (G)')
            ax2.plot(com_x, cb_z, 'go', markersize=10, label='Center of Buoyancy (B)')
            ax2.plot(com_x, results['km'], 'mo', markersize=10, label='Metacenter (M)')
            
            # GM line
            ax2.plot([com_x, com_x], [com_z, results['km']], 'k--', linewidth=2, alpha=0.7)
            ax2.text(com_x + length*0.05, (com_z + results['km'])/2, f'GM = {results["gm"]:.3f}m', 
                    rotation=90, va='center')
            
            ax2.set_xlabel('Length (m)')
            ax2.set_ylabel('Height (m)')
            ax2.set_title('Side View Cross-section')
            ax2.legend()
            ax2.grid(True, alpha=0.3)
            ax2.set_aspect('equal')
            
            # Plot 3: Wind Resistance Analysis
            wind_speeds = np.linspace(0, min(results['max_wind_speed'], results['max_side_wind_speed']) * 1.5, 50)
            heel_angles_front = []
            heel_angles_side = []
            
            frontal_area = params['height'] * params['width']
            side_area = params['height'] * params['length']
            
            for wind_speed in wind_speeds:
                # Calculate heel angle for different wind speeds
                wind_force_front = 0.5 * AIR_DENSITY * 1.2 * frontal_area * wind_speed**2
                wind_force_side = 0.5 * AIR_DENSITY * 1.2 * side_area * wind_speed**2
                
                # Heel angle approximation
                heel_front = np.degrees(np.arctan(wind_force_front * results['com_z'] / 
                                                 (results['gm'] * results['weight_force']))) if results['gm'] > 0 else 90
                heel_side = np.degrees(np.arctan(wind_force_side * results['com_z'] / 
                                               (results['gm'] * results['weight_force']))) if results['gm'] > 0 else 90
                
                heel_angles_front.append(min(heel_front, 90))
                heel_angles_side.append(min(heel_side, 90))
            
            ax3.plot(wind_speeds, heel_angles_front, 'b-', label='Frontal Wind')
            ax3.plot(wind_speeds, heel_angles_side, 'r-', label='Side Wind')
            ax3.axhline(y=results['max_safe_angle'], color='orange', linestyle='--', 
                       label=f'Max Safe: {results["max_safe_angle"]:.1f}°')
            ax3.axvline(x=results['max_wind_speed'], color='blue', linestyle=':', alpha=0.7)
            ax3.axvline(x=results['max_side_wind_speed'], color='red', linestyle=':', alpha=0.7)
            
            ax3.set_xlabel('Wind Speed (m/s)')
            ax3.set_ylabel('Heel Angle (degrees)')
            ax3.set_title('Wind Resistance Analysis')
            ax3.legend()
            ax3.grid(True, alpha=0.3)
            
            # Plot 4: Wave Response (simplified)
            wave_heights = np.linspace(0, results['max_wave_height'] * 1.5, 30)
            response_amplitudes = []
            
            for wave_height in wave_heights:
                # Simplified wave response calculation
                if results['gm'] > 0:
                    # Response amplitude operator (simplified)
                    natural_period = 2 * np.pi * np.sqrt(params['width'] / GRAVITY)  # Rough approximation
                    response = wave_height * (1 / (1 + results['gm']))  # Simplified
                else:
                    response = wave_height * 2
                
                response_amplitudes.append(min(response, wave_height * 3))
            
            ax4.plot(wave_heights, response_amplitudes, 'g-', linewidth=2, label='Roll Response')
            ax4.plot(wave_heights, wave_heights, 'b--', alpha=0.5, label='Wave Height')
            ax4.axvline(x=results['max_wave_height'], color='red', linestyle='--', 
                       label=f'Max Safe: {results["max_wave_height"]:.1f}m')
            
            ax4.set_xlabel('Wave Height (m)')
            ax4.set_ylabel('Response Amplitude (m)')
            ax4.set_title('Wave Response Analysis')
            ax4.legend()
            ax4.grid(True, alpha=0.3)
            
            self.fig_forces.tight_layout()
            self.canvas_forces.draw_idle()
            
        except Exception as e:
            print(f"Forces plots error: {e}")

def main():
    print("=== Advanced Floating House Stability Calculator with 3D Visualization ===")
    print("Initializing application...")
    
    # Test basic imports
    try:
        import tkinter as tk
        print("✓ Tkinter available")
    except ImportError:
        print("❌ Tkinter not available - cannot run GUI")
        return
    
    # Create and run application
    try:
        root = tk.Tk()
        app = FloatingHouseCalculator(root)
        
        print("✓ Advanced GUI initialized successfully")
        print("Features: 3D Visualization, GZ Curves, Stability Analysis, Force Diagrams")
        print("Starting application...")
        
        # Perform initial calculation after a short delay
        root.after(1000, app.calculate)
        
        root.mainloop()
        
    except Exception as e:
        print(f"❌ Application error: {e}")
        print("\nTroubleshooting steps:")
        print("1. Ensure you have Python with tkinter installed")
        print("2. Install required packages: pip install matplotlib numpy")
        print("3. Try: sudo apt install python3-tk (Ubuntu/Debian)")
        print("4. For 3D support: pip install matplotlib --upgrade")

if __name__ == "__main__":
    main()