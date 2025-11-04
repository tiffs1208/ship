using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class scrips : MonoBehaviour
{
    // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        
    }
}
using UnityEngine;

public class Ship : MonoBehaviour
{
    // Declare private field to store Rigidbody 2D component
    private Rigidbody2D rb2d;
    // Define movement direction (rightward for default)
    private Vector2 thrustDirection = new Vector2(1, 0);
    // Set a constant for thrust force
    private const float ThrustForce = 2.0f; // Adjust this value as needed for testing

    // Start is called before the first frame update
    void Start()
    {
        // Optimize Component Access: Get and store the Rigidbody 2D component
        rb2d = GetComponent<Rigidbody2D>();
    }

    // FixedUpdate is called at a fixed interval and is ideal for physics calculations
    void FixedUpdate()
    {
        // Detecting Input and Applying Force: Check if the 'Thrust' axis is pressed
        if (Input.GetAxis("Thrust") > 0)
        {
            // Apply a force in the direction of thrustDirection, scaled by ThrustForce
            // ForceMode2D.Force applies continuous acceleration (mass-dependent)
            rb2d.AddForce(thrustDirection * ThrustForce, ForceMode2D.Force);
        }
    }
}
